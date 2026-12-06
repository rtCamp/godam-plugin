---
name: godam-media
description: Put images and audio on a page with GoDAM. Use when adding photos, galleries, hero images, logos, podcast episodes, music or other audio to a site, landing page, portfolio, blog post, artifact or app. Use godam-upload to get files into GoDAM first, and godam-video for video.
---

# GoDAM images and audio

## Images

- Use the image CDN URL GoDAM returns; never inline large images as base64.
- Always set `alt` (describe the image; use GoDAM's AI description when available), `width` and `height` (or `aspect-ratio`), and `loading="lazy"` for images below the fold.
- Galleries and portfolios: a responsive grid, consistent aspect ratio per row, click to enlarge only if the user wants it.

<!-- TODO: if the GoDAM CDN supports resizing or format parameters, add srcset/sizes guidance here. -->

## Audio and podcasts

- Use `<audio controls preload="metadata">` with the GoDAM audio URL.
- Show the episode title, date and duration next to the player.
- Add the transcript below the player, collapsed, when GoDAM has one: it helps accessibility and search.

## Several files at once

"Use the photos in this folder" means upload them all (see `godam-upload`), keep the user's order or file-name order, and title each from its file name.
