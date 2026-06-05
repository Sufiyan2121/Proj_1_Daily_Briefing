# 📊 Daily Market & Tech Briefing — n8n Workflow

An automated daily briefing bot that sends weather + Bitcoin price to Telegram every morning at 8 AM.

## 🚀 What It Does

Every day at **8:00 AM IST**, this workflow automatically:
1. Fetches **live weather** data for Goa (wttr.in API)
2. Fetches **live Bitcoin price** (CoinGecko API)
3. Formats a clean, readable message
4. Sends it to your **Telegram**

## 📱 Sample Output

```
🌅 Good morning! Daily Briefing — Friday, 5 June 2026

─────────────────────────

🌡️ Weather — Goa
🌡️ Temperature: 27°C
☁️ Conditions: Partly Cloudy
💧 Humidity: 86%
🌬️ Wind: 6 km/h
🤔 Feels Like: 28°C

─────────────────────────

₿ Crypto Update
💰 Bitcoin: $60,212 USD
📈 24h Change: 📉 -5.53%

─────────────────────────
Have a great day! 🚀
```

## 🛠️ Tech Stack

- **n8n** — Workflow automation
- **wttr.in** — Free weather API (no key needed)
- **CoinGecko** — Free crypto API (no key needed)
- **Telegram Bot API** — Message delivery

## 📦 Workflow Nodes

```
[Schedule Trigger] → [Fetch Weather] → [Fetch Bitcoin Price] → [Format Message] → [Send to Telegram]
```

## ⚙️ Setup Instructions

1. Import `Daily Market & Tech Briefing.json` into your n8n instance
2. Create a Telegram bot via [@BotFather](https://t.me/BotFather)
3. Add your bot token to n8n Telegram credentials
4. Update the **Chat ID** in the Telegram node with your chat ID
5. Set workflow timezone to `Asia/Kolkata` in Workflow Settings
6. Activate the workflow ✅

## 🔑 Credentials Required

| Service | Type | How to Get |
|---|---|---|
| Telegram | Bot Token | [@BotFather](https://t.me/BotFather) on Telegram |

## 📁 Files

| File | Description |
|---|---|
| `Daily Market & Tech Briefing.json` | n8n workflow export |
| `n8n_daily_briefing_guide.md` | Complete step-by-step guide |

## ⚠️ Important

- Never commit your bot token or chat ID to GitHub
- The `.gitignore` is configured to protect sensitive files
