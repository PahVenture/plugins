---
name: whatsapp-media-and-stickers
description: Browse, inspect, retrieve signed links, upload, and deliver WhatsApp Business images, videos, audio notes, documents, and 512x512 WebP stickers. Use when the user asks to check workspace attachments, upload media or stickers, or send files in a WhatsApp conversation.
---

# WhatsApp Media Library & Stickers

Use this workflow when reviewing files stored in a workspace media library or preparing images, videos, voice notes, documents, and 512x512 WebP stickers for delivery.

## Step-by-Step Procedure

1. **List stored media:** Call `pvm_list_media` to view existing images, videos, audio notes, documents, and stickers along with their `file_id`, `kind`, `mime_type`, and byte size.
2. **Inspect or retrieve a file link:** Call `pvm_get_media` with `file_id` and optional `ttl_secs` (30 to 3600 seconds) to retrieve metadata and a short-lived signed access link.
3. **Upload small files or static stickers (`<= 100 KB`):** Call `pvm_upload_media_inline` with base64 content, `mime_type`, and `kind`.
4. **Upload larger files (`> 100 KB`):**
   - Call `pvm_prepare_media_upload` to validate WhatsApp size limits and receive a signed upload target and required headers.
   - Deliver the raw file bytes to the signed upload target using those exact headers, then call `pvm_finalize_media_upload` with `upload_id` to verify integrity and obtain the permanent `file_id`.
5. **Send media in a conversation:** Call `pvm_send_media` with `phone_number_id`, recipient (`to` or `recipient`), `media_type` (`image`, `video`, `audio`, `document`, or `sticker`), and `file_id` (plus optional `caption` or `voice: true` for voice notes).
