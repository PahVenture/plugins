---
name: pahventure-messaging
description: "Discover workspace status, connected WhatsApp Business lines, and route tasks to the right Pah Venture Messaging operational workflow."
---

# Pah Venture Messaging — Discovery & Operational Routing

Use this skill when connecting to a **Pah Venture Messaging** workspace, checking connected WhatsApp Business lines, or choosing the right workflow for customer messaging.

## Step-by-Step Procedure
1. **Inspect workspace & connected lines:** Call `pvm_service_status` and `pvm_list_lines` to inspect active lines, connection health, quality ratings, and Cloud API or Coexistence mode.
2. **Route to the right workflow:**
   - Reading conversations, searching history, or queuing AI reply drafts -> `whatsapp-inbox-triage`
   - Listing, syncing, creating, or sending approved WhatsApp templates -> `whatsapp-template-campaigns`
   - Listing, inspecting, uploading, or sending media and `512x512` WebP stickers -> `whatsapp-media-and-stickers`
   - Updating Business Profile details, QR codes, welcome prompts, or outbound webhooks -> `whatsapp-line-and-webhooks-ops`
3. **Prefer safe Human-in-the-Loop drafts when uncertain:** Before sending an outbound message on behalf of a team, offer to queue a pending reply draft via `pvm_create_reply_draft` so an operator can review and approve it in the portal.
4. **Respect WhatsApp 24-hour service windows:** Never send free-form messages after `service_window_expires_at` has elapsed; use an `APPROVED` template (`pvm_send_template`) instead.
5. **Support tickets:** When reporting a workspace issue, call `pvm_create_support_ticket` with a clear title, description, deterministic `idempotency_key`, and relevant workspace IDs (`phone_number_id`, `conversation_id`, `wamid`). Follow up with `pvm_list_support_tickets`, `pvm_get_support_ticket`, `pvm_add_support_ticket_comment`, `pvm_close_support_ticket`, or `pvm_reopen_support_ticket`.
