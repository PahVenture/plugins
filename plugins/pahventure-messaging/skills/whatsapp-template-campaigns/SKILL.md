---
name: whatsapp-template-campaigns
description: List, synchronize, create, delete, and send approved WhatsApp Business Utility, Marketing, and Authentication message templates. Use when the user asks to view approved WhatsApp templates, send a notification outside the 24-hour window, submit a new template for approval, or remove an unused template.
---

# WhatsApp Message Templates & Re-Engagement

Use this workflow when initiating a new WhatsApp conversation, following up after the 24-hour customer service window closes, or maintaining your workspace's message templates.

## Step-by-Step Procedure

1. **Inspect available templates:** Call `pvm_list_templates` (or `pvm_sync_templates` with `phone_number_id` to refresh approval statuses).
2. **Verify an `APPROVED` template before sending:** Check the exact `name`, `language` (such as `en_US` or `es_MX`), category, and required header or body placeholder variables.
3. **Send a template message when instructed:** Call `pvm_send_template` with `phone_number_id`, recipient `to` (E.164) or `recipient`, and the `template` payload (`name`, `language`, and `components`). Confirm recipient details with the user before sending.
4. **Create a new template:**
   - Use lowercase `snake_case` for `name` (`^[a-z0-9_]+$`) and pick the accurate category (`UTILITY`, `MARKETING`, or `AUTHENTICATION`).
   - For `IMAGE`, `VIDEO`, or `DOCUMENT` headers, reference an existing `header_file_id` from `pvm_list_media`.
5. **Delete unused templates safely:** Only call `pvm_delete_template` (`phone_number_id` and `template_name`) after the user explicitly confirms deletion.
