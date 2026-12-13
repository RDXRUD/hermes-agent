---
sidebar_position: 7
title: "WhatsApp integration: how it works"
description: "Architecture, setup choices, message flow, access control, and operations for Hermes Agent's two WhatsApp adapters"
---

# How Hermes Agent connects to WhatsApp

Hermes has two built-in WhatsApp adapters. They use the same gateway and agent loop, but have different connections to WhatsApp. Choose the transport before configuring credentials or a phone number.

| | WhatsApp (`whatsapp`) | WhatsApp Business Cloud (`whatsapp_cloud`) |
|---|---|---|
| Connection | A local Node.js [Baileys](https://github.com/WhiskeySockets/Baileys) bridge acts as a linked WhatsApp Web device | Meta sends HTTPS webhooks to Hermes; Hermes calls the Graph API to reply |
| Account | WhatsApp account paired by QR code; bot or self-chat mode | Dedicated WhatsApp Business phone number in a Meta app |
| Public inbound URL | No | Yes, with HTTPS |
| Groups | Supported with group and sender gates | Not implemented by this adapter |
| Main operational constraint | Unofficial Web protocol can change or lead to account restrictions | Meta credentials, webhook delivery, and the 24-hour customer service window |

For guided configuration, use [WhatsApp setup](./whatsapp.md) or [Business Cloud setup](./whatsapp-cloud.md). The [messaging gateway guide](./index.md) covers the shared gateway, sessions, and commands.

## Shared message path

```mermaid
flowchart LR
  A[WhatsApp user] --> B{Transport}
  B -->|Linked Web device| C[Node.js Baileys bridge]
  C -->|Authenticated local HTTP poll| D[Python whatsapp adapter]
  B -->|Meta HTTPS webhook| E[Python whatsapp_cloud adapter]
  D --> F[MessageEvent and access policy]
  E --> F
  F --> G[Gateway per-chat session]
  G --> H[AIAgent and configured model/tools]
  H --> I{Reply transport}
  I -->|Local HTTP send| C
  I -->|Graph API messages| J[Meta Cloud API]
  C --> A
  J --> A
```

The adapter normalizes inbound text, sender and chat IDs, media, and quoted replies into a `MessageEvent`. The gateway then applies its ordinary session and agent processing. Both adapters share `WhatsAppBehaviorMixin` for authorization, mention handling, and WhatsApp text formatting. The Cloud adapter deliberately uses the same default `hermes-whatsapp` toolset as the Baileys adapter. Tool access is therefore a **gateway policy decision**, not an inherent WhatsApp permission: review the toolset before letting untrusted senders reach the bot.

Source: [`whatsapp/adapter.py`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp/adapter.py), [`whatsapp_cloud/adapter.py`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp_cloud/adapter.py), and [`whatsapp_common.py`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/gateway/platforms/whatsapp_common.py).

## Path A: linked WhatsApp Web device

1. Run `hermes gateway setup` and choose WhatsApp, or run `hermes whatsapp` directly. Install Node.js 20+ and npm if needed. Scan the terminal QR code with **WhatsApp → Linked Devices → Link a Device**. The saved session lives under the agent's `platforms/whatsapp/session` directory (normally `~/.hermes/platforms/whatsapp/session`). Pairing is per agent/profile.
2. Enable the adapter and choose the account mode. For a separate bot number, use `WHATSAPP_MODE=bot`; for your own self-chat, use `WHATSAPP_MODE=self-chat`. Restrict senders with `WHATSAPP_ALLOWED_USERS`, or use the gateway's DM pairing flow. Configure group policy separately if groups are needed. See [WhatsApp setup](./whatsapp.md#step-3-configure-hermes) for the current configuration examples.
3. Start `hermes gateway` in the foreground, or install its user service with `hermes gateway install`. The Python adapter starts the Node.js bridge, passes the paired session path, and waits for the bridge to become healthy. The bridge connects to WhatsApp Web using Baileys. A public webhook or Meta app is not involved.
4. On an inbound WhatsApp event, the bridge queues a normalized message. The Python adapter requests `GET /messages` over local HTTP, checks policy, creates a `MessageEvent`, and hands it to the gateway. Text arriving rapidly in one chat can be batched before the agent turn. Outbound replies use `POST /send`; media uses the bridge's media route. The bridge sends them through the linked WhatsApp account.

The bridge binds `127.0.0.1`, and every API route requires a per-session bearer token. Hermes writes that token in the private session directory, rotates it for a new bridge, and challenges an existing bridge before adopting it. Loopback binding alone would not protect messages from other local processes. Keep the session directory and its QR-bearing `bridge.log` private; the saved WhatsApp credentials grant account access.

The bridge is a **linked device**, so a new QR scan is usually unnecessary after a gateway restart. If WhatsApp refuses an obsolete Web build, the bridge can enter a `405` reconnect loop. A `405` does not mean the account logged out: update Hermes and inspect `bridge.log` and bridge health before re-pairing. A connected socket that can no longer decrypt inbound messages is marked degraded and gives a re-pair hint. See [WhatsApp troubleshooting](./whatsapp.md#troubleshooting).

Code path: [`bridge.js`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/scripts/whatsapp-bridge/bridge.js) → [`WhatsAppAdapter._poll_messages`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp/adapter.py#L1336) → [`_build_message_event`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp/adapter.py#L1543) → gateway. Outbound: [`WhatsAppAdapter.send`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp/adapter.py#L1204) → bridge `/send`.

### Direct messages and groups

The DM sender allowlist and group policy are separate gates. `WHATSAPP_GROUP_POLICY` defaults to `pairing`, which forwards no group messages. `allowlist` requires group JIDs in `WHATSAPP_GROUP_ALLOWED_USERS`; `open` admits any group the account has joined. The sender must also pass the applicable participant gate. `WHATSAPP_REQUIRE_MENTION=true` can restrict group responses to mentions, replies to the bot, and commands. Check the [group policy reference](./whatsapp.md#group-chats-bot-mode) before enabling a shared group.

For a customer-facing bot, set an operator `home_channel`, limit admin slash commands with `allow_admin_from` and `group_allow_admin_from`, and decide whether tool progress and interim agent messages should appear in customer chats. See [customer-facing bot](./whatsapp.md#customer-facing-bot). An allowlist identifies who may invoke the agent; it does not itself reduce the tools available to those users.

## Path B: Meta WhatsApp Business Cloud API

1. Create a Meta Business account and a Meta app with WhatsApp enabled. In the API Setup page, collect the **Phone Number ID** (Meta's numeric ID, not the displayed phone number) and access token. In app settings, collect the App Secret. Run `hermes whatsapp-cloud` for the guided setup. Use a System User token for an ongoing deployment; the dashboard's temporary token expires.
2. Make the Hermes webhook reachable from Meta over HTTPS. A tunnel or reverse proxy can forward to the default local port `8090`. Configure Meta's callback URL as `https://<public-host>/whatsapp/webhook`, give Meta the exact verify token saved in Hermes, and subscribe the app to the `messages` webhook field. Set an inbound sender allowlist; without it, the adapter denies incoming users by default.
3. Meta verifies the callback with a GET request carrying `hub.verify_token` and `hub.challenge`. Hermes returns the challenge only when the configured token matches. Later, Meta POSTs webhook bodies to the same route. Hermes checks the raw body against `X-Hub-Signature-256` with the App Secret **before** JSON parsing, then checks the account/phone identity, message type, sender gate, and message ID. Missing App Secret causes inbound POSTs to be refused.
4. The adapter converts accepted DMs to `MessageEvent` objects and passes them to the gateway. It downloads inbound media through Meta's API when needed. Outbound text and media are sent with the access token to `/<api-version>/<phone-number-id>/messages` on the Graph API. Read receipts and typing also use that API. No local Node.js bridge or QR-paired session is used.

Cloud webhook `wamid` IDs are kept in a bounded **in-memory** duplicate cache. A valid webhook receives HTTP 200 after dispatch; the adapter logs message handling errors internally rather than inviting a retry of a batch whose IDs were already recorded. The cache is not durable across gateway restarts, so do not treat it as an exactly-once delivery guarantee.

The Cloud adapter currently handles direct messages only. It drops group-shaped payloads. Meta permits free-form replies only within its 24-hour customer service window after the user's last message. Hermes does not currently implement outbound template messages, so a scheduled send after that window can fail with Graph error `131047`. See [Cloud API limitations](./whatsapp-cloud.md#known-limitations).

Code path: [`_handle_verify` and `_handle_webhook`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp_cloud/adapter.py#L736) → [`_dispatch_payload`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp_cloud/adapter.py#L800) → [`_build_message_event_from_cloud`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp_cloud/adapter.py#L1048) → gateway. Outbound: [`WhatsAppCloudAdapter.send`](https://github.com/NousResearch/hermes-agent/blob/ea9b257a/plugins/platforms/whatsapp_cloud/adapter.py#L384) → Graph API.

## Operations and verification

| Symptom or check | Linked Web device | Business Cloud API |
|---|---|---|
| Confirm gateway | `hermes gateway status`; inspect the adapter and `bridge.log` | `hermes gateway status`; query local `/health` on the webhook port |
| No inbound messages | Check paired session, bridge health, DM/group gates, and Web version refusals | Check public HTTPS URL, Meta `messages` subscription, App Secret signature, Phone Number ID, and Hermes allowlist |
| No outbound replies | Check bridge health, local port ownership, and account connection | Check Graph API error, token validity, Meta recipient restrictions, and 24-hour window |
| Credentials to protect | Paired session files and bridge token | Access token, App Secret, and verify token |

For Cloud API, a manual verification request to the configured callback path should return the challenge when its verify token matches; `/health` reports whether the token and App Secret are configured, without exposing their values. For Baileys, the bridge health endpoint requires its bearer token and should not be exposed publicly. `hermes gateway status` reports saved configuration and running/connected state separately; saved credentials alone do not mean the transport is live.

## Source and scope

This explanation was checked against upstream commit [`ea9b257a`](https://github.com/NousResearch/hermes-agent/commit/ea9b257a), the [messaging gateway](https://hermesagent.com/docs/user-guide/messaging), [WhatsApp](https://hermesagent.com/docs/user-guide/messaging/whatsapp), and [Business Cloud API](https://hermesagent.com/docs/user-guide/messaging/whatsapp-cloud) guides. It describes the two built-in adapters, not the separate experimental Hermes Relay connector or a third-party WhatsApp plugin. The linked source revision makes implementation details auditable; setup requirements should be rechecked when upgrading Hermes or when Meta changes its dashboard and API.
