# Software Compatibility & Caveats

Metamanager's daemons modify media files directly on the filesystem. Other software that also reads or writes these files can cause conflicts. This page documents known interactions by software category.

---

## Backup Systems

**Categories:** rsync-based backup, tar-based archiving, agent-based backup (BackupPC, Bareos, etc.)

**Risk level:** Medium

The compression daemon creates temporary files (`*.mm_tmp`, `*.mm_remux_*.ext`) before atomically swapping them into place via `mv`. The metadata daemon uses ExifTool with `-overwrite_original`, which is **not atomic** — it reads, modifies, truncates, and rewrites the file in place.

A backup tool running concurrently could:
- Copy a partially-modified file during the ExifTool rewrite window
- Archive a `.processing` rename in progress
- Pick up temporary files created by the compress daemon

**Mitigation:** The atomic `mv` swap in the compress daemon keeps the inconsistency window very small (microseconds). For the metadata daemon, the risk window is proportional to file size.

**Recommendation:** If your backup system performs real-time file watching (inotify-based), exclude `wp-content/metamanager-jobs/` and consider scheduling bulk backups outside of high-upload periods.

---

## File Sync Services

**Categories:** Dropbox, Google Drive, Nextcloud, Owncloud, Syncthing, any FUSE-based sync

**Risk level:** High

File sync services can:
- Upload or download the same file the daemon is modifying, creating write conflicts
- Lock files during sync, causing ExifTool or jpegtran to fail
- Create duplicate or temporary copies that confuse the daemon's file tracking
- Trigger file change events that interfere with inotifywait

**Recommendation:** Disable file sync on the `wp-content/uploads/` directory while Metamanager is active, or exclude the Metamanager job queue (`wp-content/metamanager-jobs/`) from sync.

---

## Other Compression Tools

**Categories:** ShortPixel, Imagify, EWWW Image Optimizer, TinyPNG (plugin), Kraken, reSmush.it, OptiMole

**Risk level:** Low-Medium

Running multiple compression tools on the same file concurrently can cause corruption. However:
- Lossless tools (jpegtran, optipng) are idempotent — running twice produces the same result
- Metamanager checks `new_size < orig_size` before replacing, so it won't enlarge an already-compressed file
- The per-file `flock` prevents Metamanager daemon-to-daemon conflicts, but does **not** prevent conflicts with external tools

**Recommendation:** Disable other image compression plugins while Metamanager is active. If you need both, process one at a time (e.g., compress with Metamanager first, then run the other tool).

---

## ExifTool Used by Other Software

**Categories:** WordPress media plugins that call ExifTool, standalone ExifTool wrappers, photo management software

**Risk level:** Medium

If another WordPress plugin or server-side script calls ExifTool on the same file simultaneously:
- ExifTool's `-overwrite_original` is **not atomic** — two concurrent ExifTool processes writing to the same file will corrupt it
- Metamanager's per-file `flock` only prevents daemon-to-daemon conflicts, not external ExifTool calls

**Recommendation:** Ensure no other software calls ExifTool on the WordPress uploads directory concurrently. Check other media-related plugins for ExifTool usage.

---

## CDN / Offload Plugins

**Categories:** WP Offload Media, Cloudinary, Bunny CDN, Amazon S3 and CloudFront, any plugin that copies files to cloud storage

**Risk level:** Low-Medium

CDN offload plugins typically copy files to cloud storage after upload. If they modify files locally (e.g., rewriting URLs in metadata), they can conflict with concurrent daemon processing.

**Recommendation:** Process all metadata and compression before activating CDN offload. If both are active simultaneously, ensure the offload plugin reads files after daemon processing completes (Metamanager processes via WP-Cron, which fires after upload hooks).

---

## Caching Plugins

**Categories:** WP Super Cache, W3 Total Cache, LiteSpeed Cache, WP Rocket, any page/object cache

**Risk level:** Low

Page cache and object cache plugins do not touch media files. They are safe to use alongside Metamanager.

**Exception:** Some caching plugins generate WebP versions of images (e.g., LiteSpeed Cache's image optimization). If both Metamanager and such a plugin compress the same file, the result is wasteful but not destructive (lossless compression is idempotent).

---

## Multisite Considerations

- All sites share the same job queue directory (`wp-content/metamanager-jobs/`)
- All sites share the same OS daemons
- High upload volume on one site can delay processing on other sites
- The memory batch size setting is global (applies to all sites)

**Recommendation:** On multisite installations with high traffic, consider increasing PHP memory limit and the batch size setting to handle concurrent uploads from multiple sites.

---

## Disk Space Requirements

- Video remux (`ffmpeg -c copy`) creates a full copy before `mv`, requiring **2x the file's disk space** temporarily
- ExifTool's `-overwrite_original` requires enough space for the modified file plus the original
- The job queue directory can accumulate `.json` files during high-upload periods

**Recommendation:** Maintain at least 20% free disk space on the partition containing `wp-content/uploads/`.

---

## inotifywait Limits

The daemons use `inotifywait` to watch for new job files. The Linux kernel has a maximum inotify queue size per user. If thousands of job files are created faster than the daemon processes them, the inotify queue can overflow (`IN_Q_OVERFLOW`), causing events to be silently dropped.

**Mitigation:** The daemon's startup drain loop processes any pre-existing jobs before starting inotifywait. The `MAX_CONCURRENT=4` limit in the daemon scripts also throttles processing.

**Recommendation:** If you routinely upload thousands of files in bulk, increase the inotify queue size:
```bash
echo 65536 > /proc/sys/fs/inotify/max_user_watches
```
