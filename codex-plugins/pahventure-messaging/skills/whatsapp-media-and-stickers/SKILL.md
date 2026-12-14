---
name: whatsapp-media-and-stickers
description: "List, inspect, upload, and deliver WhatsApp Business images, videos, audio notes, documents, and 512x512 WebP stickers."
---

# WhatsApp Media Library & Stickers

Use this workflow when reviewing media attachments stored in a workspace or preparing media and stickers for a conversation.

## Step-by-Step Procedure
1. **Browse workspace media:** Call `pvm_list_media` to view stored images, videos, audio notes, documents, and stickers with their `file_id`, `kind`, `mime_type`, and byte size.
2. **Inspect or download a file:** Call `pvm_get_media` with `file_id` and an optional `ttl_secs` (30–3600 seconds) to obtain metadata and a short-lived signed download URL.
3. **Upload small files or static stickers (`<= 100 KB`):** Call `pvm_upload_media_inline` with base64 content, `mime_type`, and `kind`.
4. **Upload larger files (`> 100 KB`):**
   - Call `pvm_prepare_media_upload` to obtain a signed upload URL and required headers.
   - Upload the original file bytes via HTTP `PUT` to that URL, then call `pvm_finalize_media_upload` with `upload_id` to verify integrity and receive the permanent `file_id`.
5. **Deliver media in a conversation:** Call `pvm_send_media` with `phone_number_id`, recipient (`to` or `recipient`), `media_type`, and `file_id` (plus optional `caption` or `voice: true` for voice notes).
