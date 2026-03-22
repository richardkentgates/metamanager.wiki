# RSS Feed

Metamanager's RSS feed cleanup module strips the WordPress-default noise from your RSS 2.0 feed and lets you customise the channel title and copyright notice.

Settings are at **Metamanager → RSS Feed** in the WordPress admin.

---

## Why output buffering?

WordPress's `feed-rss2.php` template hardcodes several elements as inline PHP `echo` statements with no surrounding action hook. The only way to remove them is to intercept the entire feed output with `ob_start()` before the template renders, strip the unwanted elements with `preg_replace`, then flush the buffer.

The module fires `ob_start()` on `template_redirect` only when `is_feed()` is true — it has zero effect on non-feed requests.

---

## What gets stripped

| Element | Notes |
|---------|-------|
| `<wfw:commentRss>…</wfw:commentRss>` | Comment-feed URL per post |
| `<slash:comments>…</slash:comments>` | Post comment count |
| `xmlns:wfw="…"` namespace declaration | Orphaned after wfw removal |
| `xmlns:slash="…"` namespace declaration | Orphaned after slash removal |
| `<atom:link rel="self" …/>` | Self-referential link |
| `<generator>` | WordPress version string (via `the_generator` filter) |

---

## Settings reference

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable feed cleanup** | On | Master switch. When off, all other settings in this section have no effect and the feed is left entirely unmodified. |
| **Remove generator** | On | Removes the `<generator>WordPress…</generator>` tag from the channel. |
| **Remove comment elements** | On | Strips `<wfw:commentRss>`, `<slash:comments>`, their namespace declarations, and `<atom:link rel="self">` via output buffering. |
| **Use excerpt instead of full content** | Off | Replaces the post body in the feed with the excerpt. Useful for reducing feed size and encouraging click-through. |
| **Custom feed title** | *(empty)* | If set, overrides the default `<title>` in the channel. Leave blank to use the WordPress site title. |
| **Feed copyright** | *(empty)* | If set, adds a `<copyright>` element to the channel. Plain text, e.g. `© 2026 Your Name. All rights reserved.` |
