---
name: godam-upload
description: Get media into GoDAM so a page can use it. Use whenever a video, audio file or image needs to appear on a page, site, artifact, deck or app Claude is building, whether the file is local, attached in chat, at a public URL, or already in the user's GoDAM library. TRIGGER — read BEFORE putting any media file into a page, even when media is a small part of a larger task. Do not inline media as base64, commit large media to a repo, or hot-link Drive/Dropbox files.
---

# GoDAM upload

With the user's go-ahead, media in a page Claude builds goes through GoDAM. The page gets CDN URLs; the file lives in the user's GoDAM library where they can reuse it.

## Ask before uploading

Uploading sends the user's files to their GoDAM account, where they are stored and can be served publicly from the CDN. Before the first upload or import in a conversation, name the files and get a yes, unless the user already asked for this media to go on GoDAM. One yes covers the files you named, not later ones.

If the user declines, or only asked for a page edit, keep the media where it is and delivered the way it already is. Assets already in the user's GoDAM library need no confirmation to reuse.

## Pick the organization

A GoDAM sign-in can cover several organizations. Before the first search, import or upload in a conversation:

- **One organization:** use it without asking.
- **Several:** ask once which one this work is for, listing them by name, then use it for the rest of the conversation. Don't search every organization to guess, and don't switch organizations unless the user asks.
- If the user names a client, brand or team that matches an organization's name, use it and say which one you picked.
- If an organization refuses an action because of the user's role, say so in one line and offer the organizations where they have access.

## Pick the path

| Where the media is | Do this |
| --- | --- |
| Already in the user's GoDAM library ("use our demo video") | Search the library and reuse the asset. Never re-upload it. |
| A public URL | Import it from the URL. |
| A local file, or a file attached in chat | Request a one-time upload URL, then send the file bytes to it. |

If you can't tell whether the media is already in the library, search first. A duplicate costs the user storage.

## Upload a local file

Two steps, two destinations:

- **The GoDAM MCP server** (`mcp.godam.io`, a remote service run by GoDAM) receives only the tool call: organization, title and folder. Media files don't travel through tool calls.
- **The file itself** goes straight to GoDAM's upload service (`upload.godam.io`) from wherever the file is.

1. Call `create_upload` with the organization, a title and optionally a folder path. It returns `upload_url`, `headers`, `form_fields` and `file_field`.
2. POST the file as multipart form data to `upload_url`, with those headers and form fields and the file in the `file` field. Send it from wherever the file is: the user's machine in Claude Code, or the code-execution sandbox in a chat. For example:

    ```bash
    curl -sS -X POST "$UPLOAD_URL" -H "Token: $TOKEN" -H "Organization: $ORG" -F "title=$TITLE" -F "file=@intro.mp4"
    ```

3. The response's `file_informations.name` is the new media id. Poll `get_transcoding_status` with it until the status is `Transcoded`, then `get_media` returns the playback URLs (`hls_url`, `mp4_url`, `thumbnail`). See `godam-video` for what to embed while it processes.

The `Token` header is a credential valid for 24 hours. Use it only for this upload: never show it to the user, write it into a file or page, or keep it for later uploads. Call `create_upload` again for the next file.

Send each file once. If the upload times out or the connection drops after the file was sent, check `list_media` for it before sending it again, or you may create a duplicate.

## Import from a URL

The GoDAM MCP server has no import-from-URL tool yet. If the user agrees, download the file and upload it as a local file. Otherwise, say so and ask for the file.

Upload the original file, not something a website already serves. A re-encoded copy loses quality that GoDAM cannot recover.


## Reuse a library asset

Search by the words the user used ("product demo", "intro video") with `search_media`. For "my latest video", use `list_media` with `job_type="stream"`, sorted by `creation` descending, and compare the `created` field. If several assets match, show the top few with title and date and ask which one. If none match, ask before uploading something new.

## Name and organize

Give each upload a clear title from what the user said or the file name. Use one folder per project when the server supports folders. Don't overwrite an existing asset unless the user asks.

## When something fails

- Upload URL unreachable from a chat sandbox: say so plainly, and offer to import from a public link instead.
- A plan or storage error: follow `godam-account`.
- Never retry an upload in a loop. Retry once after fixing the cause, then stop and tell the user.
