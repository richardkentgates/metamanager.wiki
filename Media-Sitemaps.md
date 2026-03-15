# Media Sitemaps

Metamanager generates two XML sitemap endpoints served directly by WordPress — no static files, no caching plugins required.

| Endpoint | Content |
|----------|---------|
| `/sitemap-media.xml` | All images and (optionally) videos uploaded to the Media Library |
| `/sitemap-video.xml` | Videos sourced from self-hosted files, YouTube embeds, and Vimeo embeds in post content |

---

## Media Sitemap (`/sitemap-media.xml`)

Each `<url>` entry contains an `<image:image>` extension node for images and a `<video:video>` extension node for video attachments. Audio and PDF entries are included as plain `<url>` entries. Fields are populated from metadata stored by Metamanager:

| Sitemap field | Source |
|---------------|--------|
| `<loc>` | Attachment permalink; PDF entries use the direct file URL |
| `<image:loc>` | File URL |
| `<image:title>` | `mm_headline`, falling back to post title |
| `<image:caption>` | Post excerpt |
| `<image:license>` | Copyright field (when a URL) |
| `<image:geo_location>` | City and country when GPS is present; decimal coordinates as fallback |
| `<video:title>` | `mm_headline`, falling back to post title |
| `<video:description>` | Post excerpt |
| `<video:content_loc>` | File URL |
| `<video:duration>` | Duration in seconds (from `ffprobe` via daemon) |
| `<video:publication_date>` | `mm_date_created` field |
| `<video:rating>` | `mm_rating` field (0–5 scale) |
| `<video:family_friendly>` | `yes` when rating ≤ 4, `no` when rating > 4 |
| `<video:tag>` | `mm_keywords` — one `<video:tag>` element per keyword (max 32) |
| `<video:uploader>` | `mm_creator` — with author profile URL as `info` attribute |

---

## Video Sitemap (`/sitemap-video.xml`)

Scans all published posts for embedded video and emits one `<url>` per video found. Sources:

- **Self-hosted** — `<video src="…">` tags in post content
- **YouTube** — `<iframe>` embeds and WordPress oEmbed blocks (`youtu.be`, `youtube.com`)
- **Vimeo** — `<iframe>` embeds and WordPress oEmbed blocks (`vimeo.com`)

YouTube and Vimeo metadata (title, description, duration) is resolved via the oEmbed API and cached as transients for one week.

---

## Settings

Sitemap settings are under **Media → MM Settings → Sitemaps**. Each source can be toggled independently:

| Setting | Default | Effect |
|---------|---------|--------|
| Serve media sitemap | On | Enable / disable `/sitemap-media.xml` |
| Include image nodes | On | Toggle `<image:image>` nodes |
| Serve video sitemap | On | Enable / disable `/sitemap-video.xml` |
| YouTube embeds | On | Include YouTube sources in the video sitemap |
| Vimeo embeds | On | Include Vimeo sources in the video sitemap |
| Self-hosted video | On | Include `<video>` tag sources |

---

## Submitting to Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console) and select your property.
2. Go to **Sitemaps** in the left sidebar.
3. Enter `sitemap-media.xml` in the "Add a new sitemap" box and click **Submit**.
4. Repeat for `sitemap-video.xml`.

Sitemap XML is cached server-side for one hour and flushed automatically when content changes (post publish/update, media upload or deletion) — no manual resubmission needed.

---

## robots.txt integration

Active sitemaps are automatically appended as `Sitemap:` directives to the WordPress-generated `robots.txt`. No configuration is required — the directives appear whenever the corresponding sitemap setting is enabled:

```
Sitemap: https://example.com/sitemap-media.xml
Sitemap: https://example.com/sitemap-video.xml
```

---

## Search engine ping

Whenever a post is published, Metamanager sends a non-blocking background ping to Google and Bing notifying them of the updated sitemaps:

```
https://www.google.com/ping?sitemap=https%3A%2F%2Fexample.com%2Fsitemap-media.xml
https://www.bing.com/ping?sitemap=https%3A%2F%2Fexample.com%2Fsitemap-media.xml
```

Pings are only sent for sitemaps that are currently enabled. The request is non-blocking — it never delays the publish action.
