# Metamanager Server

**Metamanager Server** provides the OS-level daemons, systemd services, and Debian packaging for the [Metamanager WordPress plugin](https://github.com/richardkentgates/metamanager-plugin).

The server installs three daemons — compression (jpegtran/optipng/ffmpeg), metadata (ExifTool), and WebP generation (cwebp) — that poll the WordPress database via WP-CLI for jobs. All media processing happens outside PHP so WordPress never blocks on the hot path.

[![License: GPL-3.0-or-later](https://img.shields.io/badge/License-GPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Platform](https://img.shields.io/badge/Platform-Linux-FCC624?logo=linux&logoColor=black)](https://github.com/richardkentgates/metamanager#requirements)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=github-sponsors)](https://github.com/sponsors/richardkentgates)
![Status](https://img.shields.io/badge/status-stable-brightgreen)

**[Plugin docs → mm-plugin.richardkentgates.com](https://mm-plugin.richardkentgates.com)** · **[Server docs → metamanager.richardkentgates.com](https://metamanager.richardkentgates.com)**

> **Looking for the WordPress plugin?** Features, metadata fields, Schema.org, sitemaps, WP-CLI, and REST API documentation live in the [plugin repository](https://github.com/richardkentgates/metamanager-plugin).

---

## How It Works

```
WordPress (PHP)                     OS (Bash daemons)
────────────────                    ──────────────────────────────────────
Upload / scan / edit media file
       │
       ├── On upload or scan: enqueue_import_job() writes an
       │   'import' job — daemon reads embedded tags (EXIF/IPTC/
       │   XMP, ID3, QuickTime, Vorbis, GPS) and returns them
       │   as JSON. WP-Cron applies to WP fields, never overwrites.
       │
       ▼
Insert job row in DB               Daemon polls and claims job
  wp-content/metamanager-jobs/             │
  compress/  or  meta/             ◄───────┘
                                          │
                                          ▼
                                   Process file:
                                     jpegtran / optipng / cwebp  (image compression)
                                     ffmpeg                       (video remux)
                                     ExifTool                     (metadata — all types)
                                          │
                                          ▼
                                   Write result JSON to
                                    completed/  or  failed/
                                          │
WP-Cron (every 60s)        ◄─────────────┘
reads result files,
inserts into DB,
deletes result file
       │
       ▼
History table updated
(Media → Metamanager)
```

---

## Wiki Pages

| Page | Contents |
|------|----------|
| [[Installation]] | Requirements, quick install, manual install, updating |
| [[Daemon Management]] | Status, logs, restart, service unit details, job queue |

---

## Quick Install

```bash
# Import the GPG key
sudo wget -q -O /usr/share/keyrings/gcm-repo-key.gpg https://apt.richardkentgates.com/gcm-repo-key.gpg

# Add the apt repository
echo "deb [signed-by=/usr/share/keyrings/gcm-repo-key.gpg] https://apt.richardkentgates.com stable main" | sudo tee /etc/apt/sources.list.d/metamanager.list

# Install
sudo apt update && sudo apt install metamanager
```

This installs the compression and metadata daemons, systemd services (auto-enabled), and all OS dependencies. After installing, install the [WordPress plugin](https://github.com/richardkentgates/metamanager-plugin) and activate it.

---

## Links

- [GitHub repository](https://github.com/richardkentgates/metamanager)
- [Plugin repository](https://github.com/richardkentgates/metamanager-plugin)
- [Server documentation](https://metamanager.richardkentgates.com)
- [Plugin documentation](https://mm-plugin.richardkentgates.com)
- [Report an issue](https://github.com/richardkentgates/metamanager/issues)
- [Sponsor](https://github.com/sponsors/richardkentgates)
