---
name: godam-media
description: Put images and audio on a page with GoDAM. Use when adding photos, galleries, hero images, logos, podcast episodes, music or other audio to a site, landing page, portfolio, blog post, artifact or app. Use godam-upload to get files into GoDAM first, and godam-video for video.
---

# GoDAM images and audio

## Images

- Use the URLs GoDAM returns; never inline large images as base64. `get_embed` returns a ready `<img>` tag and the image URL.
- For responsive images, call `get_image_url` once per width you need (for example 480, 960 and 1920) and build `srcset` and `sizes` from them. Leave `format` empty so GoDAM picks the best format for each browser.
- Set `alt` by the image's role:
    - **Meaningful images** (product shots, portfolio work, photos that carry content): describe what the image shows. GoDAM's AI description is a starting point when available.
    - **Decorative images** (background textures, ornamental hero art, an image repeating nearby text): `alt=""`, so screen readers skip them.
- Always set `width` and `height` (or `aspect-ratio`), and `loading="lazy"` for images below the fold.
- Galleries and portfolios: a responsive grid, consistent aspect ratio per row, click to enlarge only if the user wants it.

## Audio and podcasts

- Use `embed_html` from `get_embed`: the GoDAM player for audio. If the user wants a plain player, use `<audio controls preload="metadata">` with the audio URL it returns.
- Show the episode title, date and duration next to the player.
- Add the transcript below the player, collapsed, when `get_transcription` has one: it helps accessibility and search. To create one, follow the subtitles rule in `godam-video`.

## Several files at once

"Use the photos in this folder" means upload them all (see `godam-upload`), keep the user's order or file-name order, and title each from its file name.
