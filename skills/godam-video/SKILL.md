---
name: godam-video
description: Build video into a page with GoDAM. Use when adding a video to a landing page, site, course, portfolio, blog post, artifact or app, choosing the GoDAM player or a background loop, or adding subtitles, chapters or a poster to a video. Use godam-upload to get the file into GoDAM first.
---

# GoDAM video

You are helping someone ship a page where the video just works. Build the full experience; keep questions to facts you cannot detect.

## Start here

Ask only what changes the build, and only if you weren't told:

1. **What is the page, and what should the video do there?** A hero loop, a talk people press play on, a course lesson and a product demo need different playback.
2. **Is the video already in their GoDAM library?** If yes, reuse it (see `godam-upload`).

Do not interview the user about features. Don't ask whether they want a poster or chapters. Build what fits, then say in one line what you added. Subtitles and translations cost plan minutes or the organization's AI provider credits, so see below before running them.

## Choose the embed

Call `get_embed` with the media id. It returns `embed_html`, `page_url`, `hls_url`, `mp4_url`, `thumbnail` and `public`.

| Video | Use |
| --- | --- |
| Content someone presses play to watch: a talk, demo, lesson or episode | `embed_html`: the GoDAM player in an iframe. It picks adaptive or progressive playback itself, and shows subtitles and chapters. |
| Short loop, background or hero clip, silent or music only | A `<video autoplay muted loop playsinline>` with `mp4_url` and `thumbnail` as the poster, plus a visible pause button (see below) |
| The user wants their own player | `<video>` with `hls_url` through hls.js (native in Safari) and `mp4_url` as fallback |

- Never hand-build GoDAM URLs; use what `get_embed` returns.
- A looping video must be stoppable: add a visible, keyboard-operable pause/play button with an accessible label, and when the visitor prefers reduced motion (`prefers-reduced-motion: reduce`), don't autoplay: show the poster with the play button instead.
- Give the iframe or video explicit `width`/`height` or an `aspect-ratio` so the page doesn't jump.
- Use `page_url` when the user wants a link to the video rather than an embed.
- If `public` is false, visitors can't play it: see "Public or private" in `godam-upload`.
- If the player refuses to play on the user's site, the organization may limit embeds to allowed sites: check `list_sites` and tell the user which site to add.

Detect duration and audio from the file when you can (for example with `ffprobe`) instead of asking.

## While the video processes

Transcoding takes time. Don't block the page on it:

1. Poll `get_transcoding_status` until the status is `Transcoded`. While it isn't, `get_embed` may return no `mp4_url`.
2. If the page has to ship first, show the poster or a processing placeholder where the video will go. Never point a `<video>` at a source format browsers can't play.
3. When it's ready, call `get_embed` again and put in the embed you chose above. Tell the user in one line that the video is in.

## Poster

GoDAM generates thumbnails. `list_thumbnails` shows them and which one is the poster. If the poster is a black or blurred frame, pick a clearer one with `set_thumbnail`, and say so in one line.

## Subtitles, translations and chapters

- **Subtitles:** for videos with speech that viewers press play on, call `generate_transcription` once per video. It uses the organization's transcription minutes, so check `get_account_overview` first and say in one line that you're adding subtitles. Track it with `get_transcription`. If minutes run out, follow `godam-account` and ship the page without subtitles.
- **Translations:** only when the user asks. `translate_captions` bills the organization's own AI provider key. Check `list_captions` for progress.
- **Chapters:** for long videos with clear sections, `set_chapters` adds markers to the player's timeline. Pass the full list, each chapter as `{"startTime": <seconds>, "text": "<label>"}`; chapters left out are removed, and other key names clear them all. Call `get_chapters` afterwards to check they were saved.
- Use the transcript to write the page's title, description and alt text when the user hasn't given them.

## Ship the site, not a demo

The page is the user's, not an ad for GoDAM. No "Powered by GoDAM" banners, debug panels or sample assets unless asked.
