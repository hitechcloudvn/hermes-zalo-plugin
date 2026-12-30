<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Hermes Zalo Plugin: Connects a personal Zalo account to Hermes Agent through a local Node.js sidecar"></p>

# Hermes Zalo Plugin

**English** · [Tiếng Việt](README.vi.md)

A [Hermes Agent](https://hermes-agent.nousresearch.com) platform plugin that reads and sends messages from a **personal Zalo account**. It uses `zca-js`, an **unofficial** Zalo Web API. Zalo can restrict or ban accounts that use it, so connect a secondary account, never your main one.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hermes-zalo-plugin-en.pptx), [PDF](docs/presentation/hermes-zalo-plugin-en.pdf)

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Zalo → Sidecar → Adapter → Hermes → Reply"></p>

## Important notice

- This project uses an **unofficial Zalo API**.
- Use a **secondary Zalo account**, not your primary one.
- Many friend requests or bulk messages can get the account restricted or banned.
- You are responsible for how you use this software. Follow the Zalo Terms of Service and the privacy rules that apply to you.

## Features

* Send and receive Zalo direct and group messages; images, files, stickers, reactions, typing indicators.
* Flexible chat modes: `active` / `mention_only` / `listen_only` / `mute` - switch via `/bot` commands or plain language.
* Per-group persona (mission + style) plus a global persona for "who are you?" questions.
* Keyword alerts in groups; daily digest delivered to the owner's DM at 8 AM (VN).
* Dynamic (Osin-style) reminders: multiple fire times, escalating retries, toolless-LLM composition with template fallback.
* Marketing funnel: group-member scan from `zalo.me/g/...` links, phone → UID lookup, friend requests, AI-personalized outreach, Google Sheet CRM sync.
* Generate and send HTML, PDF, PowerPoint, and Excel files; images are auto-downscaled on send.
* Auto-greet on group join; auto-accept friend requests (within the daily cap).
* Missed-call auto-reply; maintenance mode (`/bot baotri`) that auto-notifies customers.
* Legacy eKYC links (`tino.vn/ekyc/...`, `*.hitechcloud.vn/api/vneidekyc/ekyc/...`) are rewritten to the Zalo mini-app.

## Installation

1. Clone the plugin into your Hermes plugins directory:
   ```bash
   git clone https://github.com/hitechcloudvn/hermes-zalo-plugin.git ~/.hermes/plugins/hermes-zalo-plugin
   ```
2. Install the sidecar dependencies:
   ```bash
   cd ~/.hermes/plugins/hermes-zalo-plugin/sidecar
   npm ci || npm install
   ```
3. (Optional) Install extra Python packages: `google-api-python-client`, `google-auth` (Google Sheets); `Pillow` (image downscale).
4. Copy `.env.example` to `.env` (or declare the variables in your Hermes config) and fill them in.
5. Restart Hermes. On first run, scan the Zalo QR code (session is stored in `ZALO_PERSONAL_SESSION_DIR`).
6. Set `ZALO_PERSONAL_OWNER_UID` - only this UID has full control of the bot.

## Configuration

Environment variables (see also `.env.example`):

| Variable | Required | Default | Description |
|---|---|---|---|
| `ZALO_PERSONAL_OWNER_UID` | yes | - | Zalo UID of the account owner (bot operator). Only this user has full control. |
| `ZALO_PERSONAL_OWNER_USER_ID` | | = `OWNER_UID` | Hermes user_id used to map identity/memory. |
| `ZALO_PERSONAL_ALLOWED_USERS` | | - | Comma-separated Zalo UIDs also allowed to chat with the bot. |
| `ZALO_PERSONAL_SIDECAR_PORT` | | `3838` | Node.js sidecar port (127.0.0.1). |
| `ZALO_PERSONAL_PROXY` | | - | Proxy for the sidecar (`http://user:pass@host:port` or `socks5://...`). A residential proxy in the same country as the Zalo account is recommended. |
| `ZALO_PERSONAL_SESSION_DIR` | | `/opt/data/zalo` | Session + data directory. MUST be identical for the Node sidecar and the Python adapter. |
| `ZALO_PERSONAL_MAX_CONCURRENT_DOWNLOADS` | | `4` | Max concurrent media downloads in the sidecar. |
| `HITECHCLOUD_LANDING_BRIDGE_URL` | | `https://mcp.hitechcloud.vn/tools/landing_upload_image` | Server-to-server endpoint for Zalo → landing image upload. |
| `HITECHCLOUD_LANDING_BRIDGE_KEY` | | - | Dedicated key that may only call `landing_upload_image`. Read from env only - never logged, never sent to the model. |
| `ZALO_PERSONAL_GROUP_GREETING` | | `true` | Auto-greet the whole group when the bot joins (once per group). |
| `ZALO_PERSONAL_AUTO_FRIEND_ON_DM` | | `true` | Strangers DMing the bot get an automatic friend request (shares the `daily_friend_cap`). |
| `ZALO_PERSONAL_AUTO_FRIEND_MSG` | | `Mình kết bạn để tiện hỗ trợ nhé!` | Message attached to automatic friend requests. |
| `ZALO_PERSONAL_NAME_TRIGGERS` | | - | Comma-separated names that wake the bot in groups (e.g. `ông bụt,bụt`) - no @tag needed. |
| `ZALO_OWNER_NICKNAME` | | `sếp` | How the bot addresses the owner. |
| `ZALO_OWNER_NAME` | | - | Owner's real name to redact if the bot slips. Empty = no redaction. |
| `GOOGLE_TOKEN_PATH` | | - | Path to `google_token.json` (your Google OAuth) to enable Google Sheet export. |
| `ZALO_PERSONAL_HOME_THREAD` | | - | Default thread/chat ID for cron/notifications. |
| `ZALO_IMAGE_URL_ALLOWED_HOSTS` | | `mcp.hitechcloud.vn` | Allowed hosts when `zalo_send_image` fetches an `image_url` (comma-separated). SSRF guard. If overridden, include `mcp.hitechcloud.vn` yourself to keep QR sending working. |

## Tools

The bot registers 52 tools for the agent. Note: marketing/scan/friend tools must only be used for lawful purposes; daily caps exist to avoid account bans.

| Tool | Description |
|---|---|
| `zalo_groups_list` | List groups the bot has joined (group_id, member count, last activity, shared_session_id). |
| `zalo_set_chat_mode` | Owner-only: change the bot's behaviour mode for a specific chat. |
| `zalo_get_chat_mode` | Return the current mode + settings of a chat. |
| `zalo_set_digest` | Owner-only: toggle the daily 8 AM digest for a chat. |
| `zalo_set_persona` | Owner-only: update the bot's persona (name, self-intro, personality). |
| `zalo_get_persona` | Return the bot's current persona. |
| `zalo_reset_persona` | Owner-only: restore the default persona. |
| `zalo_set_chat_persona` | Owner-only: set a mission + style for one group/chat. |
| `zalo_get_chat_persona` | Owner-only: view a chat's own persona and its effective persona. |
| `zalo_group_summary` | Fetch a group's recent messages (shared session) for summaries / Q&A. |
| `zalo_react` | Drop a reaction on the latest message in the current chat. |
| `zalo_send_sticker` | Send a context-fitting sticker (keyword = emotion/meaning). |
| `zalo_set_reactions` | Owner-only: enable/disable reactions in a chat. |
| `zalo_add_keyword_alert` | Owner-only: subscribe to keyword alerts in a Zalo group. |
| `zalo_list_keyword_alerts` | List all keyword alert rules. |
| `zalo_remove_keyword_alert` | Owner-only: delete a keyword alert rule. |
| `zalo_toggle_keyword_alert` | Owner-only: enable/disable a keyword alert rule. |
| `zalo_list_products` | List the sales-mode product catalog (owner-only). |
| `zalo_add_product` | Add/upsert one product in the catalog (owner-only). |
| `zalo_update_product` | Partially update one product (owner-only). |
| `zalo_remove_product` | Remove one product from the catalog (owner-only). |
| `zalo_update_sales_rules` | Update sales-mode safety rules (cooldown, quota, avoid keywords). |
| `zalo_record_sales_pitch` | Record that a pitch was just sent - updates cooldown + daily quota. |
| `zalo_sales_quota` | Check a group's sales quota (can we pitch, why not). |
| `zalo_send_html` | Owner-only: build an HTML file from content and send it to the chat. |
| `zalo_send_pdf` | Render HTML → PDF (WeasyPrint) and send it (quotes, contracts, brochures). |
| `zalo_send_file` | Send an existing file (docx, zip, mp3…) from a public URL into the chat. |
| `zalo_send_pptx` | Build a PowerPoint from a slide spec and send it to the chat. |
| `zalo_send_xlsx` | Build an Excel workbook from a sheets/rows spec and send it. |
| `zalo_send_image` | Send an image to a customer - prefers internal `image_url`, fetched by the adapter (keeps the context small). |
| `zalo_escalate_to_owner` | DM the owner when stuck or a customer needs a human (rate-limited). |
| `zalo_friend_add` | Send a friend request to one person. |
| `zalo_friend_accept` | Accept a friend request from a uid. |
| `zalo_friend_sync` | Reconcile contacts - mark leads that accepted the friend request. |
| `zalo_send_dm` | DM one person directly, with multiple images if needed. |
| `zalo_scan_group` | Scan group members from a `zalo.me/g/...` link (no join needed; background scan spread over ~24 h). |
| `zalo_master_sheet` | Get the shared Google Sheet managing all leads + sync latest status. |
| `zalo_lookup_phones` | Map a list of phone numbers → Zalo accounts (uid, name) → leads + Sheet. |
| `zalo_marketing_prepare` | Prepare a friend/messaging batch within the daily caps - returns leads + briefs. |
| `zalo_marketing_send` | Send a prepared batch AFTER the owner approves (optional images). |
| `zalo_marketing_settings` | View/edit marketing caps, toggle auto-accept friend requests. |
| `zalo_campaign_report` | Marketing funnel report (scanned → invited → accepted → messaged). |
| `zalo_campaign_sync` | Sync the campaign's Google Sheet from the lead store. |
| `zalo_create_poll` | Create a poll in the current Zalo group. |
| `zalo_create_note` | Create a note on the group board (can pin). |
| `zalo_create_reminder` | Create a NATIVE Zalo reminder - only when the owner explicitly says "zalo". |
| `zalo_schedule_reminder` | Schedule a group reminder: the bot posts a message and @-tags the target when due. |
| `zalo_board_action` | Group board actions: list notes/polls/reminders, poll_vote, poll_lock, note_edit… |
| `zalo_read_recent_image` | Get the latest image a user sent in the current chat (last 5 kept per chat). |
| `zalo_upload_recent_image_to_landing` | Push the latest customer image to this conversation's demo landing, returns a public `image_url`. |
| `set_channel_active` | Owner-only: enable/disable one bot channel (e.g. `telegram-personal`). |
| `zalo_api_call` | Owner-only - power tool: call any zca-js method directly. |

## Owner commands (`/bot`)

Owner-only - send in the owner DM or in any group the bot is in:

| Command | Effect |
|---|---|
| `/bot status` | Show this chat's status (mode, daily_digest, chat_id). |
| `/bot mode <type>` | Change mode: `active` / `mention_only` / `listen_only` / `mute` / `default`. |
| `/bot modes` | List available modes. |
| `/bot digest <on\|off>` | Toggle the daily digest for this chat. |
| `/bot baotri` | Show maintenance mode status. |
| `/bot baotri <message+time>` | ENABLE maintenance with an auto-sent customer notice (e.g. `Bọn em bảo trì tới 15h30 hôm nay ạ`). |
| `/bot baotri on\|off` | Enable (default message) / disable maintenance mode. |
| `/bot help` | Show help. |

Chat modes:

| Mode | Behaviour |
|---|---|
| `active` | The bot replies to every message (no tag needed). |
| `mention_only` | Replies only when @mentioned or when replying to the bot (default). |
| `listen_only` | Reads + stores context, never replies. |
| `mute` | Ignores this chat entirely. |
| `default` | Follow the global config (`mention_only`). |

The owner can also just say things naturally ("em theo dõi group này tích cực" / "stop replying in here") - the bot switches modes accordingly.

## Reminders

* **Group reminders** (`zalo_schedule_reminder`): multiple fire times (`fire_times`); when due, the bot posts a reminder and @-tags the target. Escalates per attempt (softer first, firmer later).
* **Native reminders** (`zalo_create_reminder`): creates a reminder on the Zalo board - only when the owner explicitly says "zalo".
* **Reminder composition** (`reminder_compose.py`): a toolless LLM (no agent, no tools) writes the Vietnamese reminder; on error/empty it falls back to a template. The reminder body is treated as USER DATA (injection-safe), and `@All` / owner-name mentions have their `@` stripped before send.

## Media pipeline

* **Inbound media**: the sidecar streams downloads under the `media-contract.js` contract (size caps, magic-byte sniffing - file extensions are never trusted); cached at `<session_dir>/media-cache/` with content-addressed names (`<stem>-<sha256[:12]>.<ext>`).
* **Image sending** (`zalo_send_image` + `image_url_fetch.py` + `image_resize.py`): fetches images only from `ZALO_IMAGE_URL_ALLOWED_HOSTS` (SSRF guard), validates magic bytes, and downscales the longest side to 1024 (default) when Pillow is available.
* **Landing bridge** (`landing_media_bridge.py`): customer images are pushed to the conversation's demo landing **server-to-server** via `HITECHCLOUD_LANDING_BRIDGE_URL` + a dedicated key - base64 never travels through the LLM. Cache reads are fail-closed: path escapes, symlinks, non-image files, and oversize files are all rejected.
* **eKYC rewrite**: legacy eKYC links in outgoing text are rewritten to the Zalo mini-app (the token in the path is preserved).

## Tests

```bash
# Python (pytest)
python -m pytest -q

# Sidecar Node.js (node:test)
cd sidecar && npm ci || npm install && node --test
```

## License & Disclaimer

MIT, see [LICENSE](LICENSE). © 2026 HiTechCloud.VN.

This software is provided "AS IS" without warranty of any kind. Using unofficial Zalo APIs carries a risk of account limitation or suspension. The authors are not responsible for any damages, account restrictions, legal issues, or losses resulting from the use of this software. Always comply with Zalo's Terms of Service and applicable law.

## Repositories

[![CI](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-zalo-plugin/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-zalo-plugin>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-zalo-plugin>

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
