---
name: whatsapp-template-campaigns
description: "List, synchronize, create, and send approved WhatsApp Business Utility, Marketing, and Authentication message templates."
---

# WhatsApp Message Templates & Re-Engagement

Use this workflow whenever starting a new customer conversation, following up outside the 24-hour service window, or managing WhatsApp message templates.

## Step-by-Step Procedure
1. **Check available templates:** Call `pvm_list_templates` (or `pvm_sync_templates` with `phone_number_id` to refresh approval statuses).
2. **Select an `APPROVED` template:** Verify the template's exact `name`, `language` (for example `en_US` or `es_MX`), category, and required body/header variables.
3. **Send a template message:** When explicitly asked to notify a recipient, call `pvm_send_template` with `phone_number_id`, recipient `to` (E.164) or `recipient`, and the `template` payload (`name`, `language`, and `components`).
4. **Create a new template:**
   - Use lowercase `snake_case` for `name` (`^[a-z0-9_]+$`) and pick the accurate category (`UTILITY`, `MARKETING`, or `AUTHENTICATION`).
   - If the template has an `IMAGE`, `VIDEO`, or `DOCUMENT` header, reference an existing `header_file_id` from `pvm_list_media`.
5. **Clean up unused templates:** Only call `pvm_delete_template` when the user explicitly confirms removing a template by name.
