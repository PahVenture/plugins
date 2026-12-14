---
name: whatsapp-line-and-webhooks-ops
description: "Inspect WhatsApp Business line health, update Business Profile details, manage QR codes and welcome prompts, and configure outbound webhooks."
---

# WhatsApp Business Profile, QR Codes & Webhooks

Use this workflow when maintaining a connected WhatsApp Business line's public profile, scannable entry points, conversational prompts, or outbound event webhooks.

## Step-by-Step Procedure
1. **Review line status and sync state:** Call `pvm_list_lines` and `pvm_get_device_sync_state` to check connection status, quality rating, and Coexistence sync progress.
2. **Check display name approval status:** Call `pvm_get_display_name_status` to inspect the verified display name and pending change status. When the user requests a display name update, submit it via `pvm_update_display_name`. Direct sensitive security steps (such as two-step registration PIN entry or API credential creation) to the web dashboard at `https://messaging.pahventure.com/app`.
3. **Update Business Profile:** Call `pvm_get_business_profile` first, then apply requested changes via `pvm_update_business_profile` (`about`, `description`, `address`, `email`, `websites`, `vertical`, or `profile_picture_file_id`).
4. **Manage QR codes & ice-breakers:** Use `pvm_manage_qr_codes` (`list`, `create`, `delete`) for scannable WhatsApp short links and `pvm_configure_automation` for welcome messages and ice-breaker prompts.
5. **Configure outbound webhooks:** Use `pvm_manage_webhooks` (`list`, `create`, `update`, `pause`, `resume`, `test`, `deliveries`, `delete`) with HTTPS receiver URLs and standard signature formats (`pvm`, `stripe`, `standard_webhooks`, `github`, or `bearer`).
