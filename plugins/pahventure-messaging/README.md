# Pah Venture Messaging

Official Claude plugin for **Pah Venture Messaging** by **Pah Venture US, LLC**. This plugin pairs five operational WhatsApp Business workflow skills with the official remote MCP connector at `https://messaging.pahventure.com/mcp` so Claude can safely inspect and operate your authorized WhatsApp Business Cloud API and Business App Coexistence workspace across Chat, Cowork, and Claude Code.

## How to Use It

1. Add the **Pah Venture Messaging** plugin and connect the **Pah Venture Messaging** connector (`https://messaging.pahventure.com/mcp`) by signing in to your Pah Venture Messaging workspace through OAuth 2.1.
2. Ask Claude in plain language to inspect your connected WhatsApp Business lines, read recent customer conversations, search message history for an order or invoice number, check approved message templates, or queue an AI reply draft for human approval before sending.
3. For outbound actions that send messages, delete templates or webhooks, block users, or change workspace access, Claude follows the bundled skills to verify WhatsApp 24-hour customer service windows and confirm destructive or sensitive actions with you first.

## Included Skills

- `pahventure-messaging`: Workspace discovery, line health checks, workflow routing, Human-in-the-Loop draft defaults, and support ticket tracking.
- `whatsapp-inbox-triage`: Reading live customer threads, full-text message search, Coexistence mobile sync tracking, queuing AI reply drafts, and replying within the 24-hour service window.
- `whatsapp-template-campaigns`: Listing, synchronizing, creating, deleting, and sending approved WhatsApp Utility, Marketing, and Authentication message templates.
- `whatsapp-media-and-stickers`: Browsing, downloading via short-lived signed URLs, uploading small inline or large streamed attachments, and delivering images, video, audio, documents, and 512x512 WebP stickers.
- `whatsapp-line-and-webhooks-ops`: Maintaining Business Profile details, display name status requests, QR codes, welcome prompts, delivery modes, signed outbound webhooks, and workspace access governance.

## What the Connected Server's Tools Can Do

Every action runs strictly inside your OAuth 2.1 authorized workspace on `https://messaging.pahventure.com/mcp`:

- **Read and search:** Inspect workspace status, connected WhatsApp Business lines, Coexistence device sync state, contacts, live inbox conversations, full-text message history, approved templates, media library files, domain events, transactional email delivery logs, and pending AI reply drafts.
- **Send messages:** Send outbound WhatsApp text messages, media (images, video, audio, documents, and 512x512 WebP stickers), approved message templates, interactive buttons and lists, reactions, locations, contacts, and read or typing receipts, or queue pending AI reply drafts for human approval prior to delivery.
- **Create, update, and delete workspace resources:** Upload and finalize media files; submit new WhatsApp message templates for review and delete unused templates; create and delete WhatsApp QR codes; update Business Profile details, conversational ice-breakers, notification preferences, line delivery modes, and display name change requests; trigger Coexistence sync; and create, update, pause, resume, test, rotate secrets on, or delete outbound webhooks.
- **Moderate contacts and support tickets:** Block or unblock WhatsApp users, update contact marketing preferences, and create, comment on, close, or reopen workspace support tickets.
- **Manage workspace access:** List, create, and revoke scoped workspace API keys and line-onboarding sessions within your authorized workspace.

This plugin does not execute local code, does not run shell commands, and does not process payments or transfer money.

## Data and Privacy

This plugin contains only Markdown workflow instructions and the remote MCP connector reference (`https://messaging.pahventure.com/mcp`). It stores no local credentials and does not read environment variables from your machine. When you invoke a tool, Claude sends only the parameters needed for your request over HTTPS to your authorized **Pah Venture Messaging** workspace operated by **Pah Venture US, LLC** (Delaware, USA).

- **Documentation:** [https://messaging.pahventure.com/en/docs/](https://messaging.pahventure.com/en/docs/)
- **Privacy Policy (with retention schedule):** [https://messaging.pahventure.com/en/legal/privacy/](https://messaging.pahventure.com/en/legal/privacy/)
- **Terms of Service:** [https://messaging.pahventure.com/en/legal/terms/](https://messaging.pahventure.com/en/legal/terms/)
- **Support:** `messaging-support@pahventure.com`
