<div align="center">

# 📊 Daily Market & Tech Briefing
### *Your Personal AI-Powered Morning Intelligence Bot*

<br/>

![n8n](https://img.shields.io/badge/Built%20With-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Telegram](https://img.shields.io/badge/Delivers%20To-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20%F0%9F%9F%A2-brightgreen?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-100%25%20Free-gold?style=for-the-badge)
![APIs](https://img.shields.io/badge/APIs-No%20Key%20Required-blueviolet?style=for-the-badge)

<br/>

> **"Start every morning informed, not overwhelmed."**
> 
> A fully automated workflow that delivers live weather + crypto market data straight to your Telegram — every single day at 8 AM, with zero manual effort.

<br/>

---

</div>

## 📋 Table of Contents

- [🌟 Overview](#-overview)
- [✨ Features](#-features)
- [📱 Sample Output](#-sample-output)
- [🏗️ Workflow Architecture](#️-workflow-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [⚡ Quick Start](#-quick-start)
- [🔧 Setup Guide](#-setup-guide)
- [📁 Project Structure](#-project-structure)
- [🔑 Credentials](#-credentials)
- [📡 APIs Used](#-apis-used)
- [🚀 What I Learned](#-what-i-learned)
- [🗺️ Roadmap](#️-roadmap)
- [👤 Author](#-author)

---

## 🌟 Overview

This is **Project 1** of my n8n automation learning journey — a real-world, production-ready workflow that runs fully on autopilot.

Every morning at **8:00 AM IST**, n8n wakes up, pulls live data from two free public APIs, formats it into a beautiful message, and delivers it directly to my Telegram. No code to run, no browser to open, no effort needed.

This project taught me the **Trigger → Fetch → Map → Deliver** pattern — the backbone of nearly every automation ever built.

---

## ✨ Features

| Feature | Description |
|---|---|
| ⏰ **Scheduled Automation** | Runs automatically every day at 8 AM IST via Cron |
| 🌤️ **Live Weather** | Real-time temperature, humidity, wind, conditions for Goa |
| ₿ **Bitcoin Price** | Current USD price + 24-hour % change |
| 📱 **Telegram Delivery** | Beautifully formatted message sent directly to phone |
| 🆓 **100% Free** | No paid APIs, no paid services, no credit card needed |
| 🔁 **Fully Autonomous** | Zero human interaction required after setup |
| 🧩 **5 Nodes Only** | Clean, minimal, easy to understand and extend |

---

## 📱 Sample Output

Here's exactly what arrives on my Telegram every morning:

```
🌅 Good morning! Daily Briefing — Friday, 5 June 2026

─────────────────────────

🌡️ Weather — Goa
🌡️ Temperature: 27°C
☁️ Conditions: Patchy rain nearby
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

---

## 🏗️ Workflow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    DAILY BRIEFING WORKFLOW                      │
└─────────────────────────────────────────────────────────────────┘

  ┌──────────────────┐
  │  ⏰ TRIGGER       │  Cron: 0 8 * * *  →  Every day at 8:00 AM IST
  │  Schedule Trigger │
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  🌤️ FETCH        │  GET https://wttr.in/Goa?format=j1
  │  Weather API     │  Returns: temp, humidity, wind, conditions
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  ₿ FETCH         │  GET https://api.coingecko.com/...
  │  Bitcoin API     │  Returns: USD price, 24h % change
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  ✍️ FORMAT        │  Combine + format data into message string
  │  Edit Fields     │  Uses n8n expressions {{ $('node').item.json }}
  └────────┬─────────┘
           │
           ▼
  ┌──────────────────┐
  │  📱 DELIVER       │  Send formatted message to Telegram chat
  │  Telegram Node   │  Parse Mode: HTML for bold formatting
  └──────────────────┘
```

### Node Details

| # | Node Name | Type | Purpose |
|---|---|---|---|
| 1 | `Daily 8AM Trigger` | Schedule Trigger | Starts workflow at 8 AM daily |
| 2 | `Fetch Weather` | HTTP Request | Calls wttr.in weather API |
| 3 | `Fetch Bitcoin Price` | HTTP Request | Calls CoinGecko crypto API |
| 4 | `Format Message` | Edit Fields (Set) | Builds the final message |
| 5 | `Send to Telegram` | Telegram | Delivers message to phone |

---

## 🛠️ Tech Stack

<div align="center">

| Tool | Role | Cost |
|---|---|---|
| **n8n** (self-hosted) | Workflow automation engine | Free |
| **wttr.in API** | Live weather data | Free, no key |
| **CoinGecko API** | Live crypto prices | Free, no key |
| **Telegram Bot API** | Message delivery | Free |

</div>

---

## ⚡ Quick Start

> ⚠️ **Prerequisites:** n8n installed locally (`npm install -g n8n`) or n8n Cloud account. A Telegram account.

**1. Clone this repo**
```bash
git clone https://github.com/Sufiyan2121/Proj_1_Daily_Briefing.git
cd Proj_1_Daily_Briefing
```

**2. Import workflow into n8n**
- Open n8n at `http://localhost:5678`
- Go to **Workflows → Import**
- Upload `Daily Market & Tech Briefing.json`

**3. Configure credentials**
- Create a Telegram bot via [@BotFather](https://t.me/BotFather)
- Add bot token to n8n Telegram credentials
- Update Chat ID in the `Send to Telegram` node

**4. Set timezone**
- Open Workflow Settings
- Set timezone to `Asia/Kolkata`

**5. Activate**
- Toggle the workflow to **Active** ✅
- Done! First message arrives at 8 AM tomorrow

---

## 🔧 Setup Guide

<details>
<summary><b>📦 Step 1 — Install n8n</b></summary>

```bash
# Requires Node.js 18+
node --version

# Install n8n globally
npm install -g n8n

# Start n8n
n8n start

# Opens at: http://localhost:5678
```

Or use [n8n Cloud](https://app.n8n.cloud) for zero-install setup.

</details>

<details>
<summary><b>🤖 Step 2 — Create Telegram Bot</b></summary>

1. Open Telegram → search `@BotFather`
2. Send `/newbot`
3. Give it a name: `My Daily Briefing`
4. Give it a username: `yourname_daily_bot`
5. Copy the **API token** BotFather sends you
6. Search for your new bot → press **Start**

</details>

<details>
<summary><b>🆔 Step 3 — Get Your Chat ID</b></summary>

1. Open Telegram → search `@userinfobot`
2. Press **Start**
3. It replies with your numeric user ID
4. That number is your **Chat ID**

</details>

<details>
<summary><b>🔑 Step 4 — Add Credentials in n8n</b></summary>

1. Go to **Credentials** (key icon in sidebar)
2. Click **+ Add Credential**
3. Search: `Telegram API`
4. Paste your bot token
5. Click **Save and Test** → green checkmark ✅

</details>

<details>
<summary><b>⚙️ Step 5 — Configure the Workflow</b></summary>

1. Open the imported workflow
2. Click `Send to Telegram` node
3. Update **Chat ID** with your number
4. Go to Workflow Settings → set **Timezone** = `Asia/Kolkata`
5. Click **Activate** toggle

</details>

---

## 📁 Project Structure

```
Proj_1_Daily_Briefing/
│
├── 📄 Daily Market & Tech Briefing.json   # n8n workflow (importable)
├── 📖 README.md                           # This file
├── 📚 n8n_daily_briefing_guide.md         # Detailed step-by-step guide
├── 🏗️ IMPLEMENTATION_PLAN.md             # Project planning document
├── 🗺️ architecture.md                    # Architecture notes
└── 🔒 .gitignore                          # Protects secrets
```

---

## 🔑 Credentials

| Credential | Where to Get | Stored In |
|---|---|---|
| Telegram Bot Token | [@BotFather](https://t.me/BotFather) on Telegram | n8n Credentials (encrypted) |
| Telegram Chat ID | [@userinfobot](https://t.me/userinfobot) on Telegram | Telegram node config |

> 🔒 **Security Note:** Bot tokens and chat IDs are stored securely inside n8n's encrypted credentials store. They are **never** committed to this repository. The `.gitignore` is configured to prevent accidental exposure.

---

## 📡 APIs Used

### 🌤️ wttr.in — Weather API

```
Endpoint: https://wttr.in/{city}?format=j1
Auth:     None required
Limit:    Generous free tier
```

**Fields used:**
```json
{
  "current_condition": [{
    "temp_C": "27",
    "humidity": "86",
    "windspeedKmph": "6",
    "FeelsLikeC": "28",
    "weatherDesc": [{ "value": "Patchy rain nearby" }]
  }],
  "nearest_area": [{
    "areaName": [{ "value": "Goa" }]
  }]
}
```

### ₿ CoinGecko — Crypto API

```
Endpoint: https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
Auth:     None required
Limit:    10-15 calls/minute free
```

**Fields used:**
```json
{
  "bitcoin": {
    "usd": 60212,
    "usd_24h_change": -5.53
  }
}
```

---

## 🚀 What I Learned

Building this project taught me core automation concepts that apply to **every** workflow:

```
✅ How n8n workflows execute — left to right, node by node
✅ Schedule Triggers with Cron expressions (0 8 * * *)
✅ HTTP Request node — calling any REST API
✅ Navigating JSON response structures and paths
✅ n8n Expressions — {{ $json.field }} and {{ $('Node').item.json.field }}
✅ Edit Fields (Set) node — transforming and combining data
✅ Cross-node data referencing — pulling data from any previous node
✅ Telegram Bot setup — BotFather, tokens, chat IDs
✅ HTML parse mode for rich Telegram formatting
✅ Pinning test data during development
✅ Activating workflows for production
```

---

## 🗺️ Roadmap

Future enhancements planned for this project:

- [ ] 📰 Add top 3 tech news headlines (NewsAPI)
- [ ] 📈 Add stock market index (Nifty 50, Sensex)
- [ ] 🌍 Add USD/INR exchange rate
- [ ] ⛽ Add fuel price tracker
- [ ] 🎯 Add a motivational quote of the day
- [ ] 🌙 Add a daily evening summary at 9 PM
- [ ] 📊 Add weekly performance charts

---

## 👤 Author

<div align="center">

**Sufiyan**

Learning automation, one workflow at a time. 🤖

[![GitHub](https://img.shields.io/badge/GitHub-Sufiyan2121-181717?style=for-the-badge&logo=github)](https://github.com/Sufiyan2121)

---

*Part of my n8n Automation Learning Roadmap — Project 1 of many* 🗺️

⭐ **Star this repo** if you found it useful or inspiring!

</div>
