<p align="center"><img src="images/banner-en.png" alt="Hermes Zalo Plugin"></p>

# Hermes Zalo Plugin: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Connects a personal Zalo account to Hermes Agent through a local Node.js sidecar.

Download: [PowerPoint](hermes-zalo-plugin-en.pptx) · [PDF](hermes-zalo-plugin-en.pdf)

## What it helps a small team do

| Before | With this project |
| --- | --- |
| Customer questions arrive in Zalo while nobody is online | The agent answers, or passes the case to the owner |
| Reminders in group chats depend on someone remembering | The bot posts them on time and tags the right person |
| A quote has to be made in Office, then uploaded | The agent builds PDF, PowerPoint or Excel files and sends them |

## Main functions

<img src="images/features-en.png" alt="Chats and groups; Four chat modes; Persona per group; Reminders and digest; File creation; Contact follow-up">

## The path of one message

<img src="images/flow-en.png" alt="Zalo → Sidecar → Adapter → Hermes → Reply">

## What is in the repository

| Part | What it does |
| --- | --- |
| adapter.py and Python modules | Platform adapter, tools, reminders, file creation |
| sidecar/ | Node.js process with zca-js and the media contract |
| plugin.yaml | Manifest and environment variables |
| tests/, sidecar/*.test.js | Python and Node.js tests run in CI |
| .env.example | Settings to copy |

## First connection

1. Clone into ~/.hermes/plugins and install the sidecar packages
2. Fill .env with the Zalo UID of the owner
3. Restart Hermes and scan the QR code with a secondary account

```bash
# clone this repository into ~/.hermes/plugins first
cd ~/.hermes/plugins/hermes-zalo-plugin/sidecar
npm ci || npm install

cd .. && cp .env.example .env
# set ZALO_PERSONAL_OWNER_UID, restart Hermes,
# then scan the QR code with the Zalo app
```

## Risks you accept

- **Unofficial API.** Zalo can change it at any time and may lock the account
- **Bulk messages are risky.** Daily caps exist to lower the risk, they do not remove it
- **Privacy law applies.** You are responsible for consent when you scan groups or message people

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hermes-zalo-plugin-en.pdf)
