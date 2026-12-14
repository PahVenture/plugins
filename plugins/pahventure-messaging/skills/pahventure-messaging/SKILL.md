---
name: pahventure-messaging
description: Discover workspace status, connected WhatsApp Business lines, and route requests to the right Pah Venture Messaging workflow. Use when the user asks about their WhatsApp Business workspace, line health, Coexistence status, or support tickets.
---

# Pah Venture Messaging — Discovery & Operational Routing

Use this skill when connecting to a **Pah Venture Messaging** workspace, inspecting connected WhatsApp Business lines, or routing customer messaging tasks to the right operational workflow.

## Step-by-Step Procedure

1. **Inspect workspace and connected lines:** Call `pvm_service_status` and `pvm_list_lines` to inspect active workspace status, connected WhatsApp phone numbers, quality ratings, and Cloud API or Business App Coexistence mode.
2. **Route to the matching operational skill:**
   - Reading conversations, searching message history, queuing AI reply drafts, or replying to customers -> `whatsapp-inbox-triage`
   - Listing, synchronizing, creating, deleting, or sending approved WhatsApp templates -> `whatsapp-template-campaigns`
   - Browsing, downloading, uploading, or sending media files and 512x512 WebP stickers -> `whatsapp-media-and-stickers`
   - Updating Business Profile details, display name change requests, QR codes, welcome prompts, delivery modes, or outbound webhooks -> `whatsapp-line-and-webhooks-ops`
3. **Prefer safe Human-in-the-Loop drafts by default:** When drafting replies on behalf of a team, prefer queuing a pending reply draft via `pvm_create_reply_draft` so an operator can review and approve it before delivery, unless the user explicitly asks to send immediately.
4. **Respect WhatsApp 24-hour customer service windows:** Never send free-form outbound messages after `service_window_expires_at` has elapsed; switch to an `APPROVED` template (`pvm_send_template`) instead.
5. **Workspace support tickets:** When reporting a workspace incident or tracking a request, call `pvm_create_support_ticket` with a clear title, description, deterministic `idempotency_key`, and relevant workspace IDs (`phone_number_id`, `conversation_id`, `wamid`). Follow up with `pvm_list_support_tickets`, `pvm_get_support_ticket`, `pvm_add_support_ticket_comment`, `pvm_close_support_ticket`, or `pvm_reopen_support_ticket`.
