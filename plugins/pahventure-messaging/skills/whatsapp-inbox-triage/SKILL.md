---
name: whatsapp-inbox-triage
description: Inspect active WhatsApp Business conversations, look up contacts, search message history, check 24-hour customer service windows, queue AI reply drafts, and send authorized replies. Use when the user asks to check unread WhatsApp messages, find an order or invoice in chat history, draft a customer reply, or reply to a WhatsApp thread.
---

# WhatsApp Live Inbox Triage & Replies

Use this workflow when reviewing customer conversations, searching message history, preparing Human-in-the-Loop AI reply drafts, or replying inside an open WhatsApp Business customer service window.

## Step-by-Step Procedure

1. **List connected lines:** Call `pvm_list_lines` to obtain the target `phone_number_id` and confirm the line status is `CONNECTED`.
2. **Locate contacts and conversations:** Call `pvm_list_contacts` and `pvm_list_conversations` to view customer names, phone identifiers, unread counts, `last_actor`, and `service_window_expires_at`.
3. **Read history or search by keyword:** Call `pvm_list_messages` with the selected `conversation_id`, or call `pvm_search_messages` to find messages by keyword (such as an order number or invoice ID).
4. **Queue AI reply drafts for human approval by default:** Call `pvm_create_reply_draft` (passing `phone_number_id`, recipient `to` or `recipient`, optional `conversation_id`, and `body`) to add a proposed reply to the approval queue, and inspect pending drafts with `pvm_list_reply_drafts`.
5. **Send directly only when explicitly requested:**
   - Verify `service_window_expires_at` is open before sending free-form replies (`pvm_send_text`, `pvm_send_media`, `pvm_send_interactive`, `pvm_send_reaction`, `pvm_send_location_or_contacts`, or `pvm_mark_read_and_typing`).
   - If the 24-hour service window has expired, switch to an approved template using `pvm_send_template`.
6. **Track Coexistence mobile activity:** Call `pvm_get_state_events` with your last `since_seq` to observe messages sent from the WhatsApp Business mobile app.
