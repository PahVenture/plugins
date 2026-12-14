---
name: whatsapp-line-and-webhooks-ops
description: Inspect WhatsApp Business line health, update Business Profile details and display name requests, manage QR codes, welcome prompts, delivery modes, blocked users, outbound webhooks, and scoped workspace access. Use when the user asks to configure a WhatsApp line, update profile info, create QR codes, or manage webhooks.
---

# WhatsApp Line Configuration, Profiles & Webhooks

Use this workflow when maintaining a connected WhatsApp Business line's profile, scannable entry points, delivery behavior, moderation controls, or outbound webhooks.

## Step-by-Step Procedure

1. **Check line health and sync state:** Call `pvm_list_lines` and `pvm_get_device_sync_state` to inspect connection status, quality rating, and Coexistence sync progress.
2. **Manage Display Name requests:** Call `pvm_get_display_name_status` to check the verified display name and pending change status, and submit approved name changes via `pvm_update_display_name`. Direct two-step registration PIN activation to the Pah Venture Messaging web dashboard (`https://messaging.pahventure.com/app`).
3. **Update Business Profile:** Call `pvm_get_business_profile` first, then apply user-requested updates with `pvm_update_business_profile` (`about`, `description`, `address`, `email`, `websites`, `vertical`, or `profile_picture_file_id`).
4. **Manage QR codes, ice-breakers, and delivery mode:**
   - Use `pvm_manage_qr_codes` (`list`, `create`, `delete`) for WhatsApp short links and QR codes.
   - Use `pvm_configure_automation` for welcome messages and conversational ice-breaker prompts.
   - Use `pvm_set_line_delivery_mode` to switch a line between `full_memory` and `direct_relay`.
5. **Moderate users and notification preferences:** Use `pvm_manage_block_users` (`block`, `unblock`), `pvm_manage_contact_preferences`, and `pvm_get_notification_preferences` / `pvm_update_notification_preferences` only on explicit user request.
6. **Configure outbound webhooks:** Use `pvm_manage_webhooks` (`list`, `create`, `update`, `pause`, `resume`, `rotate_secret`, `test`, `deliveries`, `delete`) with HTTPS receiver endpoints and standard signature formats (`pvm`, `stripe`, `standard_webhooks`, `github`, or `bearer`). Always ask for user confirmation before deleting endpoints or rotating secrets.
7. **Workspace access governance:** Only list, create, or revoke scoped workspace API keys (`pvm_manage_api_keys`) or onboarding sessions (`pvm_manage_saas_connect_sessions`) when explicitly instructed by an authorized workspace owner, and never ask users to paste secrets or passwords into chat.
