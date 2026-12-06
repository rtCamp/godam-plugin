---
name: godam-video
description: Build video into a page with GoDAM. Use when adding a video to a landing page, site, course, portfolio, blog post, artifact or app, choosing adaptive (HLS) or progressive playback, or adding subtitles and AI-generated titles to a video. Use godam-upload to get the file into GoDAM first.
---

# GoDAM video

You are helping someone ship a page where the video just works. Build the full experience; keep questions to facts you cannot detect.

## Start here

Ask only what changes the build, and only if you weren't told:

1. **What is the page, and what should the video do there?** A hero loop, a talk people press play on, a course lesson and a product demo need different playback.
2. **Is the video already in their GoDAM library?** If yes, reuse it (see `godam-upload`).

Do not interview the user about features. Don't ask whether they want subtitles, a poster or a title. Build what fits, then say in one line what you added.

## Choose the delivery

| Video | Delivery |
| --- | --- |
| Speech or content someone presses play to watch, about a minute or longer | Adaptive streaming (HLS) |
| Short loop, background or hero clip, silent or music only | Progressive MP4, `autoplay muted loop playsinline` |

Detect duration and audio from the file when you can (for example with `ffprobe`) instead of asking.

## Embed

- Use the CDN URLs GoDAM returns: HLS manifest, MP4, thumbnail. Never hand-build CDN URLs.
- HLS plays natively in Safari. Elsewhere, load hls.js and attach the manifest, with the MP4 as fallback.
- Always set a poster from the GoDAM thumbnail, explicit `width`/`height` or `aspect-ratio`, and `preload="metadata"`.
- Captions: add a `<track kind="subtitles">` when GoDAM has a transcript for the asset.

<!-- TODO: if GoDAM ships an embeddable player script or iframe, make it the default here and keep the <video> + hls.js pattern as the fallback. -->

## While the video processes

Transcoding takes time. Don't block the page on it:

1. As soon as the upload finishes, embed a browser-playable URL that GoDAM actually returned for the asset (for example an MP4), with the poster. If GoDAM has returned no playable URL yet (a MOV or other source browsers can't play), show the poster or a processing placeholder instead. Never point a `<video>` at a source format browsers can't play.
2. When the asset is ready, switch to the delivery you chose above: the HLS manifest for adaptive, or the processed MP4 for progressive. Don't switch a progressive loop or hero clip to HLS.
3. Tell the user in one line what happens when processing finishes. Mention an upgrade to adaptive streaming only when you chose HLS.

## AI features (v1.1)

When the server supports it, request transcription for videos with speech, and use GoDAM's AI summary to write the page's title, description and alt text. Transcription minutes depend on the user's plan: check account status rather than assuming a quota. If the limit is hit, follow `godam-account` and ship the page without subtitles.

## Ship the site, not a demo

The page is the user's, not an ad for GoDAM. No "Powered by GoDAM" banners, debug panels or sample assets unless asked.
