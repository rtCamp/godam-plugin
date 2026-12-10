---
name: godam-upload
description: Get media into GoDAM so a page can use it. Use when the user wants their video, audio or images hosted on GoDAM, asks to upload, import or embed media with GoDAM, or asks to reuse media from their GoDAM library, whether the file is local, attached in chat, at a public URL, or already in the library.
---

# GoDAM upload

When the user wants media hosted on GoDAM, it goes through GoDAM with their go-ahead. The page gets CDN URLs; the file lives in the user's GoDAM library where they can reuse it.

## Ask before uploading

Uploading or importing sends the user's files to their GoDAM account. Media made public for a page can be played by anyone with the link. Before the first upload or import in a conversation, name the files and get a yes, unless the user already asked for this media to go on GoDAM. One yes covers the files you named, not later ones.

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
| A public link to the file | `import_media_from_url`. GoDAM fetches it itself. |
| A local file, or a file attached in chat | `create_upload`, then send the file to the upload service. |
| A new version of media already on a page | `create_upload` with `replace_media_id`. The id and embed stay the same. |

If you can't tell whether the media is already in the library, search first. A duplicate costs the user storage. After an upload finishes transcoding, `find_similar_media` shows whether the same file was already there.

## Public or private

Media on a page anyone can open must be public. Pass `public=true` to `create_upload` or `import_media_from_url` when the media is for such a page, and tell the user in the same line where you ask before uploading. This needs an Owner, Manager or Creator role.

For media already in the library, `get_embed` says whether it is public. If it isn't, ask the user, then call `move_or_edit_media` with `public=true`.

## Upload a local file

Two steps, two destinations:

- **The GoDAM MCP server** (`mcp.godam.io`, a remote service run by GoDAM) receives only the tool call: organization, title, folder, visibility and file size. Media files don't travel through tool calls.
- **The file itself** goes straight to GoDAM's upload service (`upload.godam.io`) from wherever the file is.

### In a chat, check the sandbox can reach GoDAM first

In claude.ai, Claude Desktop and Claude mobile, the file goes from the code-execution sandbox, which reaches only the domains its network settings allow. Before asking for the file or calling `create_upload`, check once per conversation:

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://upload.godam.io/
```

Use the upload host the GoDAM server's instructions name, if they name a different one. Any HTTP status from GoDAM, such as the 404 its bare address returns, means it is reachable. A connection or proxy error, or a 403 saying the host is not allowed, means the sandbox blocks it. Then, before trying the upload, tell the user in a few lines:

- To let Claude upload for them, add `upload.godam.io` to the allowed domains under **Settings → Capabilities**. On a Team or Enterprise plan, an admin does this in the organization settings. Then ask again; if it is still blocked, start a new chat.
- Until then, they can upload the file in GoDAM themselves and tell you its name, and you find it with `search_media`. Or they can share a public link to the file for `import_media_from_url`.

Media already in the library never needs this. Claude Code needs no check: the file goes from the user's computer.

1. Call `create_upload` with the organization, a title, `public` as decided above, `size_bytes` (the file's size) and optionally a folder path. It returns `upload_url`, `headers`, `form_fields` and `file_field`.
2. POST the file as multipart form data to `upload_url`, with every header in `headers`, every entry in `form_fields`, and the file in the `file_field` field. Leaving out a form field changes the upload: without `public`, for example, the media stays private and won't play on the page. Send it from a shell or sandbox: the user's machine in Claude Code, or the code-execution sandbox in a chat. Never from JavaScript in the page you're building: the upload service refuses it. For example:

    ```bash
    # Copy every name and value from create_upload's response; don't add, drop or change any.
    # One -H per entry in headers, one --form-string per entry in form_fields,
    # and the file under the name in file_field.
    curl -sS -X POST "<upload_url>" \
      -H "<header name>: <header value>" \
      --form-string "<form field name>=<form field value>" \
      -F "<file_field>=@intro.mp4"
    ```

3. Read the response body, not just the status code: a refused upload or replace can still return HTTP 200 with `success: false` and a message. Relay that message. Otherwise `file_informations.name` is the media id. Poll `get_transcoding_status` with it until the status is `Transcoded`, then `get_embed` returns what to put on the page. See `godam-video` for what to show while it processes.

The `Token` header works once, for this organization, for one hour. Never show it to the user or write it into a file or page. Call `create_upload` again for each file.

Send each file once. If the upload times out or the connection drops after the file was sent, check `list_media` for it before sending it again, or you may create a duplicate.

## Import from a link

Call `import_media_from_url` with a direct link to the file, the organization, a title, `public` and optionally a folder. It returns the media `id`; poll `get_transcoding_status` with it until `Transcoded`. Links to private or internal addresses are refused. A link to a web page, not a file, won't work: ask for the file's own link or the file itself.

Import the original file, not something a website already serves. A re-encoded copy loses quality that GoDAM cannot recover.


## Reuse a library asset

Search by the words the user used ("product demo", "intro video") with `search_media`. For "my latest video", use `list_media` with `job_type="stream"`, sorted by `creation` descending, and compare the `created` field. If several assets match, show the top few with title and date and ask which one. If none match, ask before uploading something new.

## Name and organize

Give each upload a clear title from what the user said or the file name. Put a project's media in one folder, such as the site or campaign name. Replace an existing asset's file only when the user asks.

## When something fails

- Upload URL unreachable from a chat sandbox, even after the check: give the same options as in "In a chat, check the sandbox can reach GoDAM first".
- An import refused or failed: say why in one line and ask for the file instead.
- A plan or storage error: follow `godam-account`.
- Never retry an upload in a loop. Retry once after fixing the cause, then stop and tell the user.
