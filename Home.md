# Metamanager

**Metamanager** is a WordPress plugin that provides lossless compression for images, video, and audio; bidirectional metadata sync between WordPress fields and embedded file tags (EXIF/IPTC/XMP, ID3, QuickTime atoms, Vorbis comments, and XMP); PDF metadata import; and automatic front-end Schema.org JSON-LD and Open Graph output for all media types — all powered by OS-level daemons and native WordPress APIs.

[![License: GPL-2.0-or-later](https://img.shields.io/badge/License-GPL--2.0--or--later-blue.svg)](https://www.gnu.org/licenses/gpl-2.0)
[![WordPress](https://img.shields.io/badge/WordPress-6.2%2B-blue)](https://wordpress.org)
[![PHP](https://img.shields.io/badge/PHP-8.0%2B-purple)](https://php.net)
[![Status](https://img.shields.io/badge/status-stable-green)](https://github.com/richardkentgates/metamanager/releases)

---

## Why Metamanager

WordPress's built-in media handling is PHP-only. PHP cannot do lossless JPEG, PNG, or WebP compression, has no native video remux, and its metadata tools are limited to basic EXIF with no IPTC or XMP support. Metamanager offloads all media work to the OS where purpose-built tools — `jpegtran`, `optipng`, `cwebp`, `ffmpeg`, and `ExifTool` — do the job properly.

PHP's role is coordinator only: write the instruction, let the daemon execute it.

---

## How It Works

```
WordPress (PHP)                     OS (Bash daemons)
─────────────────                   ──────────────────────────────────────
Upload / scan / edit media file
       │
       ├── On upload or scan: enqueues an 'import' job — daemon
       │   reads embedded tags and returns them as JSON. WP-Cron
       │   applies tags to empty WordPress fields — never overwrites.
       ▼
Write job JSON to                   inotifywait detects new file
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

## Features

**Compression**
- Lossless JPEG via `jpegtran` (no re-encoding, no pixel changes)
- Lossless PNG via `optipng`
- Lossless WebP via `cwebp -lossless`
- Video container remux via `ffmpeg -c copy` (no transcoding)

**Metadata**
- Bidirectional sync: import on upload or library scan, write-back on save
- 11 custom fields per file: Creator, Copyright, Owner, Headline, Credit, Keywords, Date Created, Rating, City, State/Province, Country
- GPS coordinates imported from camera EXIF automatically
- Images: EXIF + IPTC + XMP written simultaneously
- MP3: ID3 tags · MP4/MOV/M4A: QuickTime atoms · OGG/FLAC: Vorbis · AVI/WAV/WMV/WMA/PDF: XMP
- Write-back verification: daemon re-reads file after metadata write; discrepancies flagged on the attachment edit screen
- Auto-embed site provenance control: Publisher and Website embedding can be disabled in **Media → MM Settings → Metadata Embedding**

**Front-end**
- Schema.org JSON-LD: `ImageObject`, `VideoObject` (with `duration`), `AudioObject` (with `duration`), `DigitalDocument`
- Open Graph tags per media type
- `<link rel="license">` for URL-format copyright values
- XML media sitemap (`/sitemap-media.xml`) — cached for 1 hour, automatically added to `robots.txt`, with Google/Bing ping on publish
- XML video sitemap (`/sitemap-video.xml`) — self-hosted, YouTube, and Vimeo embeds

**Web-layer metadata (SEO)**
- Titles and descriptions — per-post/term/user templates with token variables
- Open Graph and Twitter/X Card — all content types, per-post image override
- Schema.org JSON-LD — 20+ types: Article, Product, FAQ, HowTo, Event, LocalBusiness, BreadcrumbList, and more
- XML sitemap index at `/sitemap.xml` (cached, auto-flushed on content changes) + per-type sub-sitemaps
- Dynamic `robots.txt` — live-served, customisable, auto-appended `Sitemap:` directive
- HTML sitemap shortcode `[mm_sitemap]`
- Business profile — LocalBusiness JSON-LD, contact card block, vCard/JSON export
- Author archive Person JSON-LD
- Head hygiene — removes WordPress noise tags, orphan/thin content audits

**RSS Feed Cleanup**
- Strips WordPress's default RSS 2.0 noise via output buffering: `<wfw:commentRss>`, `<slash:comments>`, `xmlns:wfw`, `xmlns:slash`, `<atom:link rel="self">`
- Generator tag removal via `the_generator` filter
- Excerpt vs full-content toggle, custom channel title and copyright
- Configured from **Metamanager → RSS Feed**

**WordPress Integration**
- Native dashboard fields, job dashboard, Media Library column with pending-queue indicators
- WP-CLI command group: `wp metamanager compress|import|scan|queue|stats`
- Full REST API under `metamanager/v1`
- REST API access control: disable or restrict to an IP allowlist
- Upload receipt emails (batched, 60-second window)
- Native auto-updates via GitHub releases; post-update notice to restart OS daemons
- Multisite compatible
- Clean uninstall with opt-in data removal

---

## Wiki Pages

| Page | Contents |
|------|----------|
| [[Installation]] | Requirements, quick install, manual install, updating |
| [[Configuration]] | Settings: compression, REST API, upload notifications, uninstall |
| [[Metadata Fields]] | Full tag mapping tables for every supported file type |
| [[Schema and Open Graph]] | JSON-LD output, Open Graph tags, license link |
| [[Media Sitemaps]] | `/sitemap-media.xml` and `/sitemap-video.xml` — settings, field mapping, Google Search Console |
| [[RSS Feed]] | Feed cleanup settings — what gets stripped, why, and all options |
| [[WP-CLI]] | All five commands with flags and examples |
| [[REST API]] | All endpoints, parameters, authentication, access control |
| [[Daemon Management]] | Status, logs, restart, service unit details |
| [[Uninstall]] | Admin route, daemon removal, manual SQL cleanup |
| [[Credits]] | Open source tools and licenses |
| [[Contributing]] | Local dev setup, running PHPStan, CI jobs, submitting changes |
