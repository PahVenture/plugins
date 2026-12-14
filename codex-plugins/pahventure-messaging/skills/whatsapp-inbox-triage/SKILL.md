---
name: whatsapp-inbox-triage
description: "Inspect active WhatsApp Business conversations, search message history, check 24-hour customer service windows, queue AI reply drafts, and send authorized replies."
---

# WhatsApp Live Inbox Triage & Replies

Use this workflow when reviewing customer conversations, searching past messages, drafting replies for human approval, or replying inside an open WhatsApp Business service window.

## Step-by-Step Procedure
1. **List connected lines:** Call `pvm_list_lines` to obtain the target `phone_number_id` and confirm `meta_status` is `CONNECTED`.
2. **Inspect conversations:** Call `pvm_list_conversations` to view recent threads, unread counts, `last_actor`, and `service_window_expires_at`.
3. **Read messages or search history:** Call `pvm_list_messages` with the selected `conversation_id`, or call `pvm_search_messages` to find messages by keyword (such as order numbers or invoice IDs).
4. **Use Human-in-the-Loop AI reply drafts by default:** Call `pvm_create_reply_draft` to place a proposed reply into the workspace approval queue, and inspect queued drafts with `pvm_list_reply_drafts`.
5. **Respect the 24-hour service window when sending directly:**
   - Only send directly when explicitly instructed by the user.
   - If `service_window_expires_at` is open, use `pvm_send_text`, `pvm_send_media`, `pvm_send_interactive`, `pvm_send_reaction`, or `pvm_send_location_or_contacts`.
   - If the 24-hour window is closed, send an approved template using `pvm_send_template`.
6. **Stay in sync with Coexistence mobile activity:** Call `pvm_get_state_events` with your last `since_seq` to observe new messages and mobile app echoes.
