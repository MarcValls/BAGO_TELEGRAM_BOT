# 🤖 BAGO Telegram Bot

Full-featured Telegram bot with MiniApp integration, built with the BAGO framework.

## Features

- 📋 **Task management** — create, list and complete tasks from Telegram
- ⚡ **BAGO commands** — run any `bago` CLI command via `/hacer <cmd>`
- 🧠 **Intent detection** — free-text messages interpreted automatically
- 🔘 **Inline keyboards** — interactive menus with action buttons
- 📱 **Telegram MiniApp** — embedded web UI accessible via `/app`
- 📣 **Multi-channel notify** — Telegram + WhatsApp (Green API) + ntfy push

## Structure

```
BAGO_TELEGRAM_BOT/
├── bot/
│   ├── bago_telegram_daemon.py   # Main bot (python-telegram-bot v20)
│   ├── notify_bago.py            # Universal notification dispatcher
│   ├── notify_whatsapp.py        # WhatsApp via Green API
│   └── notify.py                 # Low-level notify helpers
├── miniapp/
│   ├── bago_miniapp_server.py    # FastAPI server for MiniApp
│   └── static/                   # MiniApp frontend assets
├── setup_telegram.sh             # Interactive setup wizard
└── docs/
    └── SETUP.md
```

## Quick start

```bash
# 1. Install dependencies
pip install python-telegram-bot fastapi uvicorn requests

# 2. Configure your bot token
export TELEGRAM_BOT_TOKEN="your_token_here"  # from @BotFather

# 3. Run the bot
python bot/bago_telegram_daemon.py

# 4. (optional) Run MiniApp server
python miniapp/bago_miniapp_server.py
```

## Bot commands

| Command | Description |
|---------|-------------|
| `/start` | Register / welcome message |
| `/menu` | Main menu with action buttons |
| `/estado` | BAGO status with inline buttons |
| `/sprint` | Active workflow info |
| `/tareas` | List pending tasks |
| `/tarea <text>` | Create new task |
| `/hacer <cmd>` | Execute BAGO command |
| `/git` | Last commits + options |
| `/nota <text>` | Save a note |
| `/logs` | Tail recent logs |
| `/app` | Open MiniApp (WebApp) |
| `/ayuda` | Full command reference |
| _free text_ | Intent detection → auto response |

## WhatsApp notifications (optional)

Uses [Green API](https://console.green-api.com) — free tier, no monthly fees:

```bash
python bot/notify_bago.py --setup   # interactive wizard
python bot/notify_bago.py --test    # send test message
```

## Requirements

| Package | Version |
|---------|---------|
| python-telegram-bot | ≥ 20.0 |
| fastapi | ≥ 0.100 |
| uvicorn | ≥ 0.20 |
| requests | ≥ 2.28 |
| BAGO framework | ≥ 3.3 |

## Related repos

- [BAGO](https://github.com/MarcValls/BAGO) — main framework
- [BAGO_MUSIC_PIPELINE](https://github.com/MarcValls/BAGO_MUSIC_PIPELINE) — music production pipeline
- [ISO_GAME](https://github.com/MarcValls/ISO_GAME) — isometric game engine
