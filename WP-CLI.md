# WP-CLI

Metamanager registers a `wp metamanager` command group. **WP-CLI 2.0+ is required.**

---

## `compress`

Queue lossless compression for one or all compressible attachments. Images are processed by `jpegtran` (JPEG), `optipng` (PNG), or `cwebp -lossless` (WebP). Video is remuxed losslessly via `ffmpeg -c copy`. Audio and PDF have no compression step.

```bash
wp metamanager compress           # all compressible files
wp metamanager compress all       # explicit — same as above
wp metamanager compress 42        # single attachment by ID
wp metamanager compress all --force  # re-queue already-compressed files
```

| Flag | Description |
|------|-------------|
| `--force` | Re-queue files that have already been compressed. Without this flag, already-compressed files are skipped. |

---

## `import`

Queue an import job for each file. The metadata daemon reads embedded tags from the file (EXIF/IPTC/XMP, ID3, QuickTime atoms, Vorbis comments, XMP) and returns them as structured JSON. WP-Cron picks up the result and populates **empty** WordPress fields — existing user-set values are **never overwritten**. All MM-managed fields are stored after import, empty or not, so the full field table is always visible on the attachment edit screen.

Tag sources by format:
- Images: EXIF / IPTC / XMP
- MP4 / MOV / M4A: QuickTime atoms
- MP3: ID3 tags
- OGG / FLAC: Vorbis comments
- AVI / WAV / WMV / WMA / PDF: XMP

```bash
wp metamanager import             # all supported files
wp metamanager import all         # explicit — same as above
wp metamanager import 42          # single attachment by ID
```

---

## `scan`

Queue daemon jobs for every library file **not yet processed** by Metamanager. For each unsynced file: queues an import job (daemon reads embedded tags → WP-Cron applies to WordPress fields), then queues a metadata-embedding job and (for images and video) a compression job — mirroring the upload path exactly. Already-synced files are skipped.

Good for first run after activation on a site with an existing media library.

```bash
wp metamanager scan
```

---

## `embed`

Queue metadata-embedding daemon jobs for one attachment or all supported media. Unlike `import` (which reads tags *from* the file into WordPress), `embed` writes WordPress field values *back into* the file via ExifTool. Works for images, video, audio, and PDF.

Already-completed files are skipped unless `--force` is passed.

```bash
wp metamanager embed             # all supported files
wp metamanager embed all         # explicit — same as above
wp metamanager embed 42          # single attachment by ID
wp metamanager embed all --force # re-queue already-embedded files
```

| Flag | Description |
|------|-------------|
| `--force` | Re-queue files that already have a completed metadata job. |

---

## `queue status`

Print pending job counts by type and current daemon health.

```bash
wp metamanager queue status
```

```
+-------------+---------+
| Type        | Pending |
+-------------+---------+
| Compression | 4       |
| Metadata    | 12      |
| Total       | 16      |
+-------------+---------+
Compress daemon: running
Metadata daemon: running
```

---

## `stats`

Show aggregate compression savings from the full job history.

```bash
wp metamanager stats
```

```
+----------------------+-------------------+
| Metric               | Value             |
+----------------------+-------------------+
| Total jobs           | 1,240             |
| Completed            | 1,198             |
| Failed               | 12                |
| Unique attachments   | 403               |
| Bytes saved          | 17.69 MB (9.1%)   |
+----------------------+-------------------+
```
