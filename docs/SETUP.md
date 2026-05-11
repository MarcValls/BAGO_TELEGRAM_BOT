# BAGO Telegram Bot — Setup Guide

## 1. Create a bot with BotFather

1. Open Telegram → search `@BotFather`
2. Send `/newbot`
3. Choose a name and username (must end in `bot`)
4. Copy the **HTTP API token** you receive

## 2. Environment variables

```bash
export TELEGRAM_BOT_TOKEN="7123456789:AAxxxxxxxxxxxxxxxxxxxxx"
export BAGO_PADRE_PATH="/path/to/BAGO"   # optional: auto-detected if in same parent dir
```

On Windows (PowerShell):
```powershell
$env:TELEGRAM_BOT_TOKEN = "7123456789:AAxxxxxxxxxxxxxxxxxxxxx"
```

## 3. MiniApp setup (optional)

The MiniApp requires a public HTTPS URL. Options:
- **ngrok** (development): `ngrok http 8080`
- **Cloudflare Tunnel** (free): `cloudflared tunnel --url http://localhost:8080`
- Any VPS with NGINX + SSL

Set the URL in BotFather:
1. `/mybots` → select your bot → `Bot Settings` → `Menu Button` → set URL

## 4. WhatsApp via Green API

1. Visit https://console.green-api.com
2. Create a free Developer instance
3. Scan the QR code with WhatsApp (Menu → Linked Devices)
4. Copy `idInstance` and `apiTokenInstance`
5. Run: `python bot/notify_bago.py --set-wa-instance ID TOKEN`

## 5. ntfy push (lightweight alternative)

```bash
# Install ntfy client
pip install ntfy

# Subscribe to your channel
ntfy subscribe bago-alerts
```

Then in `notify_config.json`:
```json
{
  "provider": "ntfy",
  "ntfy_topic": "bago-alerts"
}
```
