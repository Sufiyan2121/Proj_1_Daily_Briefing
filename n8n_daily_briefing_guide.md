# n8n Project 1 — The Daily Market & Tech Briefing
## Complete Implementation Guide: Start to Finish

> **Phase:** 1 — Canvas & Data Mastery | **Difficulty:** ⭐ Beginner | **Duration:** 2–4 hours | **Cost:** ✅ 100% Free  
> **Prerequisite:** n8n installed and running locally (self-hosted) or n8n Cloud free tier. A Telegram account.

---

## Table of Contents

1. [What This Project Is](#1-what-this-project-is)
2. [What You Will Learn](#2-what-you-will-learn)
3. [What You Will Build](#3-what-you-will-build)
4. [Core Concepts — Understand This First](#4-core-concepts--understand-this-first)
   - 4.1 [How n8n Workflows Work](#41-how-n8n-workflows-work)
   - 4.2 [What Nodes Are](#42-what-nodes-are)
   - 4.3 [What Expressions Are](#43-what-expressions-are)
   - 4.4 [The Trigger → Fetch → Map → Deliver Pattern](#44-the-trigger--fetch--map--deliver-pattern)
5. [Before You Begin — Setup](#5-before-you-begin--setup)
   - 5.1 [Install n8n](#51-install-n8n)
   - 5.2 [Create Your Telegram Bot](#52-create-your-telegram-bot)
   - 5.3 [Get Your Telegram Chat ID](#53-get-your-telegram-chat-id)
   - 5.4 [Understand the Free APIs](#54-understand-the-free-apis)
6. [Step 1 — Create a New Workflow](#6-step-1--create-a-new-workflow)
7. [Step 2 — Add the Schedule Trigger](#7-step-2--add-the-schedule-trigger)
8. [Step 3 — Fetch Weather Data](#8-step-3--fetch-weather-data)
9. [Step 4 — Explore and Understand the Weather Response](#9-step-4--explore-and-understand-the-weather-response)
10. [Step 5 — Fetch Bitcoin Price Data](#10-step-5--fetch-bitcoin-price-data)
11. [Step 6 — Explore and Understand the Crypto Response](#11-step-6--explore-and-understand-the-crypto-response)
12. [Step 7 — Format the Message with a Set Node](#12-step-7--format-the-message-with-a-set-node)
13. [Step 8 — Connect Telegram Credentials](#13-step-8--connect-telegram-credentials)
14. [Step 9 — Add the Telegram Delivery Node](#14-step-9--add-the-telegram-delivery-node)
15. [Step 10 — Test the Full Workflow](#15-step-10--test-the-full-workflow)
16. [Step 11 — Customize and Extend](#16-step-11--customize-and-extend)
17. [Step 12 — Activate and Monitor](#17-step-12--activate-and-monitor)
18. [Complete Workflow Overview](#18-complete-workflow-overview)
19. [How to Know You're Done](#19-how-to-know-youre-done)
20. [Common Errors and Fixes](#20-common-errors-and-fixes)
21. [What Comes Next](#21-what-comes-next)

---

## 1. What This Project Is

This is your first n8n automation. It is intentionally simple — but the pattern you learn here is the backbone of nearly every automation you will ever build.

Every morning at 8:00 AM, this workflow will automatically:
1. **Wake up** on its own (no manual trigger needed)
2. **Fetch** current weather data for your city from a free API
3. **Fetch** the current Bitcoin price from a free API
4. **Format** both pieces of data into a clean, human-readable message
5. **Send** that message to your personal Telegram account

You will receive something like this every morning:

```
☀️ Good morning! Here's your daily briefing for Tuesday, 17 June 2025.

🌡️ Weather (Goa): 31°C — Partly Cloudy
💧 Humidity: 74% | 🌬️ Wind: 18 km/h

₿ Bitcoin: $67,432.00 USD
📈 24h Change: +2.3%

Have a great day!
```

No Python. No code. Just visual nodes connected together.

---

## 2. What You Will Learn

By the end of this project you will know how to:

- Navigate the n8n canvas — adding, connecting, and configuring nodes
- Use the **Schedule Trigger** to run workflows automatically on a time-based schedule
- Use the **HTTP Request** node to call any REST API and receive JSON responses
- Navigate JSON response structures using n8n's built-in data explorer
- Use **expressions** (`{{ }}` syntax) to reference data from previous nodes
- Use the **Set** node to build new data objects and compose messages
- Connect **Telegram credentials** and send messages via the Telegram node
- **Test** individual nodes and the full workflow end-to-end
- **Activate** a workflow so it runs automatically without any manual action

---

## 3. What You Will Build

A five-node workflow:

```
[Schedule Trigger] → [HTTP: Weather] → [HTTP: Bitcoin] → [Set: Format] → [Telegram: Send]
```

Every node passes its output to the next. The final Telegram node sends a formatted message to your phone every morning.

---

## 4. Core Concepts — Understand This First

Read this section before touching the canvas. Understanding these four concepts will make every step obvious.

---

### 4.1 How n8n Workflows Work

```
A workflow is a series of steps called NODES connected by lines called CONNECTIONS.

Data flows LEFT to RIGHT through connections.
Each node receives data, does something with it, and passes the result forward.

  [Node A] ──► [Node B] ──► [Node C]
  
  Node A runs first.
  Its output becomes Node B's input.
  Node B's output becomes Node C's input.
  
Everything in n8n is just: receive data → process data → pass data forward.
```

---

### 4.2 What Nodes Are

```
Nodes are the building blocks of every workflow. Each node has ONE job.

Types of nodes you use in this project:

  TRIGGER nodes: Start the workflow. Always the leftmost node.
    → Schedule Trigger: "Run this workflow every day at 8 AM"
  
  ACTION nodes: Do something — call an API, transform data, send a message.
    → HTTP Request: "Call this URL and give me the response"
    → Set:          "Build a new data object with these fields"
    → Telegram:     "Send this message to this chat"
  
Every node has a SETTINGS panel on the right when you click it.
You configure nodes by filling in the fields in this panel.
```

---

### 4.3 What Expressions Are

```
Expressions are how you reference data from previous nodes.
They are written inside double curly braces: {{ }}

WITHOUT expressions (static — always the same):
  Message: "It is 30°C today."   ← hardcoded, never changes

WITH expressions (dynamic — pulls live data):
  Message: "It is {{ $json.current_condition[0].temp_C }}°C today."
                         ↑ This pulls the temperature from the JSON
                           response of the previous HTTP Request node.

The key variable you'll use most:
  $json         → the JSON output of the current (or referenced) node
  $('Node Name').item.json   → data from a specific named node

Examples:
  {{ $json.temperature }}                        → from current node
  {{ $('HTTP Request').item.json.price }}        → from named node
  {{ new Date().toLocaleDateString() }}          → JavaScript expression
```

---

### 4.4 The Trigger → Fetch → Map → Deliver Pattern

```
This is the fundamental pattern of ALL automations. Remember it:

  TRIGGER:  Something starts the workflow
            (a schedule, a webhook, an email, a button click)
            
  FETCH:    Get the data you need
            (call APIs, read databases, read files)
            
  MAP:      Shape the data into the format you need
            (transform, filter, combine, format)
            
  DELIVER:  Send the result somewhere useful
            (Telegram, email, Slack, database, spreadsheet)

Every project in this roadmap, no matter how complex,
is just an elaboration of this same four-step pattern.
```

---

## 5. Before You Begin — Setup

### 5.1 Install n8n

**Option A — Run locally with npm (recommended for learning):**

```bash
# Requires Node.js 18+. Check with:
node --version

# Install n8n globally
npm install -g n8n

# Start n8n
n8n start

# n8n opens at: http://localhost:5678
# Create your account on first launch
```

**Option B — Run with Docker:**

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8nio/n8n

# Opens at: http://localhost:5678
```

**Option C — n8n Cloud (no install):**
- Go to https://app.n8n.cloud
- Sign up for a free account
- You get a full n8n instance in your browser immediately

**Verify n8n is working:**
- Open http://localhost:5678 (or your cloud URL)
- You should see the n8n dashboard with an empty canvas
- If you see this, you are ready

---

### 5.2 Create Your Telegram Bot

You need a Telegram Bot to send messages. Creating one takes about 3 minutes.

**Step 1: Open Telegram and find BotFather**
- Open Telegram on your phone or desktop
- In the search bar, type `@BotFather`
- Tap on the official BotFather (has a blue verified checkmark)

**Step 2: Create a new bot**
- Type `/start` and press send
- Type `/newbot` and press send
- BotFather asks: "What is the name of your bot?"
  - Type a display name: `My Daily Briefing`
- BotFather asks: "What is the username of your bot?"
  - Must end in `bot`. Type something like: `myDailyBriefing_bot`
  - If taken, try a different name

**Step 3: Save your bot token**
- BotFather replies with a message containing your **HTTP API token**
- It looks like: `7234567890:AAFbGcHdIeJfKgLhMiNjOkPlQmRnSoTpUq`
- **Copy this token and save it somewhere safe** — you will need it in Step 8
- Do NOT share this token with anyone

**Step 4: Start your bot**
- Find your new bot in Telegram by searching its username
- Click **Start** or type `/start`
- This is required before the bot can message you

---

### 5.3 Get Your Telegram Chat ID

n8n needs to know WHERE to send the message (your chat ID).

**Method A — Use a helper bot:**
- In Telegram, search for `@userinfobot`
- Type `/start`
- It replies with your user ID — this is your **chat ID**
- Save this number (it looks like `987654321`)

**Method B — Use the Telegram API directly:**
1. In your browser, paste this URL (replace `YOUR_BOT_TOKEN` with your actual token):
   ```
   https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
   ```
2. Send a message to your bot from Telegram
3. Refresh the browser URL
4. Look for `"chat":{"id":XXXXXXXXX}` in the JSON response
5. That number is your chat ID

---

### 5.4 Understand the Free APIs

This project uses two completely free APIs — no API keys, no accounts required.

**API 1 — Weather: wttr.in**
```
URL: https://wttr.in/{city}?format=j1

Examples:
  https://wttr.in/Goa?format=j1
  https://wttr.in/Mumbai?format=j1
  https://wttr.in/Delhi?format=j1

What it returns: A large JSON object with current conditions,
temperature, humidity, wind speed, and a 3-day forecast.

Key fields we use:
  .current_condition[0].temp_C         → temperature in Celsius
  .current_condition[0].humidity       → humidity percentage
  .current_condition[0].windspeedKmph  → wind speed
  .current_condition[0].weatherDesc[0].value → description ("Sunny", "Cloudy", etc.)
```

**API 2 — Bitcoin Price: CoinGecko**
```
URL: https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true

What it returns:
{
  "bitcoin": {
    "usd": 67432.00,
    "usd_24h_change": 2.31
  }
}

Key fields:
  .bitcoin.usd          → current price in USD
  .bitcoin.usd_24h_change → 24-hour % change
  
No API key required. Free tier allows 10-15 calls/minute.
```

**Test these URLs in your browser right now** before building anything. Paste them into your address bar and confirm you see JSON data. This verification step prevents wasted troubleshooting time later.

---

## 6. Step 1 — Create a New Workflow

**When to do this:** First thing. Always start fresh workflows with a name so you don't lose your work.

1. Open n8n at `http://localhost:5678`
2. On the dashboard, click the **"+ New workflow"** button (top right)
3. You land on a blank canvas with a grey grid background
4. At the top, click the workflow name (it says **"My workflow"** by default)
5. Rename it to: **`Daily Market & Tech Briefing`**
6. Press **Enter** to confirm

**Save immediately:**
- Press `Ctrl+S` (Windows/Linux) or `Cmd+S` (Mac)
- Or click the **Save** button in the top right

> **Golden rule:** Save after every node you add. n8n auto-saves in cloud mode but not in local mode.

**What you should see:**
- Empty canvas with a grid
- Workflow name "Daily Market & Tech Briefing" at the top
- A small **"+"** button in the center of the canvas (this is how you add nodes)

---

## 7. Step 2 — Add the Schedule Trigger

**When to do this:** After naming the workflow. The Schedule Trigger is always the first node.  
**Why:** Every workflow needs a starting point. The Schedule Trigger tells n8n "run this workflow at this time every day."

### Add the node

1. Click the **"+"** button in the center of the canvas
2. A node picker panel slides in from the right
3. In the search box, type: `Schedule`
4. You see **"Schedule Trigger"** in the results — click it
5. The node appears on the canvas and its settings open on the right

### Configure the Schedule Trigger

The settings panel shows several fields. Fill them in as follows:

**Trigger Interval:**
- Click the dropdown that says "Days"
- Select: **"Cron Expression"**
- Why: Cron gives you precise control. "Days" would work too, but Cron is the industry standard.

**Cron Expression field appears. Enter:**
```
0 8 * * *
```

**Reading this cron expression:**
```
0 8 * * *
│ │ │ │ └── Day of week (every day)
│ │ │ └──── Month (every month)
│ │ └────── Day of month (every day)
│ └──────── Hour (8 = 8 AM)
└────────── Minute (0 = :00)

Translation: "At minute 0 of hour 8, every day, every month, every weekday"
= Every day at 8:00 AM
```

**Timezone (important):**
- Scroll down in the settings panel
- Look for **"Timezone"** setting
- Click the dropdown and select your local timezone
- For India: select `Asia/Kolkata`
- This ensures 8 AM means YOUR 8 AM, not UTC 8 AM

**Rename the node:**
- At the top of the settings panel, you see the node name field showing "Schedule Trigger"
- Click it and rename to: **`Daily 8AM Trigger`**
- Press Enter

**What the node looks like when configured correctly:**
- Shows a clock icon
- The small label underneath shows the cron schedule
- The node has a single output arrow on the right side

### Save

Press `Ctrl+S` / `Cmd+S`

---

## 8. Step 3 — Fetch Weather Data

**When to do this:** After the trigger is configured and saved.  
**Why:** We need live weather data. The HTTP Request node calls any URL and returns the response as structured data.

### Add the HTTP Request node

1. Hover over the **right side of the Schedule Trigger node** — you see a grey **"+"** arrow appear
2. Click that **"+"** — this adds a connected node to the right
3. The node picker opens — search for: `HTTP Request`
4. Click **"HTTP Request"** — it appears connected to the trigger

### Configure HTTP Request for Weather

The settings panel for HTTP Request has many fields. Configure only what is needed:

**Method:**
- Already set to `GET` — leave it as is
- GET means "fetch data from this URL" (read-only, no data sent)

**URL field:**
```
https://wttr.in/Goa?format=j1
```
- Replace `Goa` with your city if different
- The `?format=j1` tells wttr.in to return structured JSON (not HTML)
- Keep the URL exactly as written — case matters

**Authentication:**
- Leave as **"None"** — wttr.in is a free public API, no auth needed

**Send Query Parameters, Headers, Body:**
- Leave all as **"Off"** or default
- We are already putting parameters in the URL string itself

**Rename the node:**
- Rename to: **`Fetch Weather`**

### Test this node immediately

**Always test each node before moving on.** This is critical.

1. With the `Fetch Weather` node selected, click the **"Test step"** button (bottom of settings)
   - Or press `Ctrl+Enter` / `Cmd+Enter`
2. n8n sends the HTTP request right now
3. If successful, the node turns **green** and shows a data table below
4. You see output data with dozens of fields

**What a successful response looks like:**
- Node turns green ✓
- Bottom panel shows "Output" with JSON data
- You can see fields like `nearest_area`, `current_condition`, `weather`

**If you see an error:**
- Check your internet connection
- Verify the URL is correct (paste it in a browser tab first)
- Check that there are no spaces in the URL
- See the [Common Errors](#20-common-errors-and-fixes) section

### Save

Press `Ctrl+S` / `Cmd+S`

---

## 9. Step 4 — Explore and Understand the Weather Response

**When to do this:** Right after successfully testing the Fetch Weather node. Before moving on.  
**Why:** You need to know exactly which fields contain the data you want. The JSON is large — this step maps the treasure.

### Use the Output Panel

After testing, the output panel at the bottom shows:
- **Table view** — a spreadsheet-like view
- **JSON view** — raw JSON structure
- **Schema view** — the shape of the data

Click **"JSON"** tab to see the raw response.

### Navigate the JSON structure

The weather JSON is nested. Here is the path to the fields you need:

```json
{
  "current_condition": [
    {
      "temp_C": "31",                           ← TEMPERATURE
      "humidity": "74",                         ← HUMIDITY  
      "windspeedKmph": "18",                    ← WIND SPEED
      "weatherDesc": [
        {
          "value": "Partly Cloudy"              ← DESCRIPTION
        }
      ],
      "FeelsLikeC": "36"                        ← FEELS LIKE
    }
  ],
  "nearest_area": [
    {
      "areaName": [{ "value": "Goa" }]          ← CITY NAME
    }
  ]
}
```

**How to read the path:**

`current_condition[0].temp_C`
- `current_condition` → go into this array
- `[0]` → take the first (and only) element
- `.temp_C` → get this field

**In n8n expressions, this becomes:**
```
{{ $json.current_condition[0].temp_C }}
{{ $json.current_condition[0].humidity }}
{{ $json.current_condition[0].windspeedKmph }}
{{ $json.current_condition[0].weatherDesc[0].value }}
```

### Use n8n's Data Pinning

n8n has a powerful feature: you can **pin** test data so the node always has data available when you configure downstream nodes (without having to re-run the API call every time).

1. In the output panel, look for the **"Pin data"** button (pin icon)
2. Click it — the node now shows a pin icon
3. Pinned data stays available when you work on other nodes
4. This is especially useful to avoid hitting API rate limits during development

---

## 10. Step 5 — Fetch Bitcoin Price Data

**When to do this:** After understanding the weather response structure.

### Add another HTTP Request node

1. Hover over the right side of the `Fetch Weather` node
2. Click the **"+"** to add a connected node
3. Search for `HTTP Request` and click it
4. A new HTTP Request node appears, connected to the weather node

### Configure for Bitcoin Price

**Method:** `GET` (leave as default)

**URL:**
```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
```

Copy this URL exactly. It contains:
- `ids=bitcoin` → we want bitcoin data
- `vs_currencies=usd` → price in USD
- `include_24hr_change=true` → also give us 24-hour % change

**Authentication:** None

**Rename the node:** `Fetch Bitcoin Price`

### Test this node

1. Click **"Test step"** button
2. Node turns green ✓
3. Output shows the JSON response

**Expected response:**
```json
{
  "bitcoin": {
    "usd": 67432,
    "usd_24h_change": 2.3147
  }
}
```

**The paths you need:**
```
{{ $json.bitcoin.usd }}           → current price
{{ $json.bitcoin.usd_24h_change }}  → 24h % change
```

### Note on Data Flow

At this point, `Fetch Bitcoin Price` receives the **weather data** as its input (from the previous node). That is fine — the HTTP Request node ignores its input and calls the URL you specified. Both sets of data are available downstream by referencing nodes by name.

### Save

Press `Ctrl+S` / `Cmd+S`

---

## 11. Step 6 — Explore and Understand the Crypto Response

**When to do this:** Right after testing the Bitcoin node.

### Map the Bitcoin JSON

The CoinGecko response is simpler than the weather response:

```json
{
  "bitcoin": {
    "usd": 67432,
    "usd_24h_change": 2.3147298
  }
}
```

**In n8n expressions:**
```
{{ $json.bitcoin.usd }}
{{ $json.bitcoin.usd_24h_change }}
```

**Tip — Formatting numbers:**

Bitcoin prices have many decimal places. To round to 2 decimal places:
```
{{ $json.bitcoin.usd.toFixed(2) }}
```

For the 24h change (show + sign when positive):
```
{{ $json.bitcoin.usd_24h_change > 0 ? '+' : '' }}{{ $json.bitcoin.usd_24h_change.toFixed(2) }}%
```

### Referencing Previous Node Data

When you are in the `Set` node (Step 7), you will need data from BOTH the weather node AND the bitcoin node. Here is how to reference by node name:

```
Weather data (from 2 nodes back):
{{ $('Fetch Weather').item.json.current_condition[0].temp_C }}

Bitcoin data (from the immediately previous node):
{{ $json.bitcoin.usd }}
```

The `$('Node Name').item.json` syntax lets you reference ANY node by name. This is one of n8n's most powerful features — you are not limited to just the previous node.

### Pin this data too

Click the pin icon on the `Fetch Bitcoin Price` output panel to pin the test data.

---

## 12. Step 7 — Format the Message with a Set Node

**When to do this:** After both API nodes are tested and working.  
**Why:** The `Set` node is where you transform raw API data into a clean, readable Telegram message. This is the "Map" step in the Trigger→Fetch→Map→Deliver pattern.

### Add the Set node

1. Hover over the right side of `Fetch Bitcoin Price`
2. Click **"+"** → search for `Set` → click it
3. Rename it: **`Format Message`**

### Configure the Set node

The Set node lets you create new fields. You will create one field called `message` that contains the full formatted briefing text.

**In the Set node panel:**

1. Make sure **"Keep Only Set"** is toggled to **ON**
   - This means only the fields you define pass to the next node
   - Without this, ALL data from all previous nodes would flood through

2. Click **"Add Value"** → select **"String"**

3. **Name field:** `message`

4. **Value field:** Click the field and enter the expression below

**Copy this expression into the Value field:**

```
🌅 <b>Good morning! Daily Briefing — {{ new Date().toLocaleDateString('en-IN', {weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'}) }}</b>

─────────────────────────

🌡️ <b>Weather — {{ $('Fetch Weather').item.json.nearest_area[0].areaName[0].value }}</b>
🌡️ Temperature: <b>{{ $('Fetch Weather').item.json.current_condition[0].temp_C }}°C</b>
☁️ Conditions: {{ $('Fetch Weather').item.json.current_condition[0].weatherDesc[0].value }}
💧 Humidity: {{ $('Fetch Weather').item.json.current_condition[0].humidity }}%
🌬️ Wind: {{ $('Fetch Weather').item.json.current_condition[0].windspeedKmph }} km/h
🤔 Feels Like: {{ $('Fetch Weather').item.json.current_condition[0].FeelsLikeC }}°C

─────────────────────────

₿ <b>Crypto Update</b>
💰 Bitcoin: <b>${{ Number($('Fetch Bitcoin Price').item.json.bitcoin.usd).toLocaleString() }}</b> USD
📈 24h Change: {{ $('Fetch Bitcoin Price').item.json.bitcoin.usd_24h_change > 0 ? '📈 +' : '📉 ' }}{{ Number($('Fetch Bitcoin Price').item.json.bitcoin.usd_24h_change).toFixed(2) }}%

─────────────────────────
Have a great day! 🚀
```

### Understanding the expressions used

**Date formatting:**
```javascript
{{ new Date().toLocaleDateString('en-IN', {weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'}) }}
// → "Tuesday, 17 June 2025"
```

**Number formatting (adds commas to price):**
```javascript
{{ Number($('Fetch Bitcoin Price').item.json.bitcoin.usd).toLocaleString() }}
// → "67,432" instead of "67432"
```

**Conditional emoji based on 24h change:**
```javascript
{{ $('Fetch Bitcoin Price').item.json.bitcoin.usd_24h_change > 0 ? '📈 +' : '📉 ' }}
// → If positive: "📈 +" | If negative: "📉 "
```

**HTML Bold formatting for Telegram:**
- `<b>text</b>` makes text **bold** in Telegram (when parse mode is HTML)
- Telegram supports basic HTML in messages

### Test the Set node

1. Click **"Test step"**
2. The output panel shows your `message` field
3. Click on the value to expand it — you should see the formatted text
4. Verify all values are populated (not empty, not "undefined")

**If you see `undefined` in the output:**
- The expression path is wrong
- Go back and check the exact field names from the API responses
- Use the JSON view to verify the exact path

### Save

Press `Ctrl+S` / `Cmd+S`

---

## 13. Step 8 — Connect Telegram Credentials

**When to do this:** Before adding the Telegram node. Credentials must be set up first.  
**Why:** n8n stores API credentials securely so you don't have to re-enter them in every node. One credential configuration, used everywhere.

### Add Telegram Credentials

1. In the top-left menu, click the hamburger/menu icon (≡)
2. Navigate to **Settings → Credentials** (or click the key icon in the left sidebar)
3. Click **"+ Add Credential"**
4. Search for `Telegram` → click **"Telegram API"**

### Fill in the credentials

**Access Token field:**
- Paste your bot token from Step 5.2
- Example: `7234567890:AAFbGcHdIeJfKgLhMiNjOkPlQmRnSoTpUq`

**Name the credential:**
- At the top, name it: `Telegram Bot - Daily Briefing`

5. Click **"Save"** (or **"Save and Test"** if the button exists)

### Verify the credential works

If there is a **"Test"** button, click it. n8n will call the Telegram API and confirm the token is valid. You should see a green checkmark.

**If test fails:**
- Double-check the token — it must be copied exactly as BotFather sent it
- No spaces before or after the token
- Ensure the token starts with a number (your user ID), then a colon, then letters

---

## 14. Step 9 — Add the Telegram Delivery Node

**When to do this:** After credentials are saved and the Set node is tested.  
**Why:** This is the final "Deliver" step — sends your beautifully formatted message to Telegram.

### Add the Telegram node

1. Hover over the right side of the `Format Message` (Set) node
2. Click **"+"** → search for `Telegram` → click **"Telegram"**
3. Rename it: **`Send Briefing`**

### Configure the Telegram node

**Credential:**
- Click the credential dropdown
- Select `Telegram Bot - Daily Briefing` (the one you just created)

**Resource:**
- Set to: **`Message`** (default)

**Operation:**
- Set to: **`Send Message`** (default)

**Chat ID field:**
- Enter your Telegram chat ID from Step 5.3
- Example: `987654321`
- This tells the bot which chat to send the message to

**Text field:**
- Click the **expression** button (the `{}` icon or toggle to Expression mode)
- Enter: `{{ $json.message }}`
- This pulls the `message` field from the `Format Message` Set node output

**Parse Mode:**
- Set to: **`HTML`**
- This enables the `<b>bold</b>` formatting in your message
- Without this, the `<b>` tags show as literal text

**Disable Link Preview (optional):**
- Toggle **"Disable Web Page Preview"** to **ON**
- Prevents Telegram from generating link previews for any URLs in the message

### Test the Telegram node

1. Click **"Test step"**
2. If everything is configured correctly:
   - The node turns **green**
   - You receive the formatted message on your **Telegram phone app** immediately
3. Check your phone — the message should arrive within seconds

**What to check in the message:**
- ✓ Date is correct and formatted
- ✓ Temperature shows a number (not "undefined")
- ✓ Weather description shows (e.g., "Partly Cloudy")
- ✓ Bitcoin price shows with commas (e.g., "$67,432")
- ✓ 24h change shows with correct emoji (📈 or 📉)
- ✓ Bold text renders correctly (not literal `<b>` tags)

**If the message doesn't arrive:**
- Check that you clicked **Start** on your bot in Telegram
- Verify the Chat ID is correct
- See the [Common Errors](#20-common-errors-and-fixes) section

### Save

Press `Ctrl+S` / `Cmd+S`

---

## 15. Step 10 — Test the Full Workflow

**When to do this:** After all nodes are configured and individually tested.  
**Why:** Individual node tests don't catch connection issues or data flow problems. A full workflow test confirms everything works end-to-end.

### Run the complete workflow manually

1. Look at the top of the n8n canvas
2. Find the **"Test workflow"** button (or **"Execute Workflow"**)
3. Click it — this runs the ENTIRE workflow from the trigger to the final node

**What happens:**
- Each node highlights as it executes
- Green = success
- Red = error (click the node to see the error details)
- Data flows visually from left to right
- You can watch each node's output appear in real-time

### Verify the execution

After the test run:

1. Check that ALL nodes show green
2. Check your Telegram — you should receive another message
3. Click on any node to inspect its input and output data
4. Use the **"Execution Log"** (clock icon in the left sidebar) to review what happened

### Review the execution log

The execution log shows:
- When the workflow ran
- How long each node took
- Whether each node succeeded or failed
- The data at each step

Click on the execution entry → click on any node → see "Input" and "Output" tabs with the actual data.

---

## 16. Step 11 — Customize and Extend

**When to do this:** After the basic workflow is tested and working. Customize before activating.

### Customization 1 — Add more crypto prices

Want Ethereum price too? Add another HTTP Request node between the Bitcoin node and the Set node.

**New HTTP Request node — Ethereum:**
```
URL: https://api.coingecko.com/api/v3/simple/price?ids=ethereum&vs_currencies=usd&include_24hr_change=true
```

Then add to your Set node message:
```
⟠ Ethereum: <b>${{ Number($('Fetch Ethereum Price').item.json.ethereum.usd).toLocaleString() }}</b> USD
```

### Customization 2 — Change your city

Simply update the wttr.in URL in the `Fetch Weather` node:
```
https://wttr.in/Mumbai?format=j1
https://wttr.in/Bangalore?format=j1
https://wttr.in/New+Delhi?format=j1    ← use + for spaces
```

### Customization 3 — Add Gold or Silver prices

```
URL: https://www.goldapi.io/api/XAU/USD
(Note: Free tier has 100 requests/month — check the limit)
```

### Customization 4 — Send to a group or channel

To send to a Telegram group:
1. Add your bot to the group
2. Get the group chat ID (negative number, like `-1001234567890`)
3. Use the group chat ID in the Telegram node's Chat ID field

### Customization 5 — Change the schedule

For different schedules, update the cron expression:

```
Every day at 7:30 AM:     30 7 * * *
Weekdays only at 8 AM:    0 8 * * 1-5
Twice daily (8 AM + 8PM): 0 8,20 * * *
Every Monday at 9 AM:     0 9 * * 1
```

### Customization 6 — Add weather forecast

The wttr.in API also returns a 3-day forecast. Access it like this:
```javascript
{{ $('Fetch Weather').item.json.weather[0].maxtempC }}  ← today's max temp
{{ $('Fetch Weather').item.json.weather[1].maxtempC }}  ← tomorrow's max temp
```

### Customization 7 — Add a motivational quote

Add another HTTP Request node:
```
URL: https://api.quotable.io/random
```

Then in your message:
```
💬 <i>"{{ $('Fetch Quote').item.json.content }}"</i>
— {{ $('Fetch Quote').item.json.author }}
```

---

## 17. Step 12 — Activate and Monitor

**When to do this:** Only after you have successfully tested the complete workflow manually.  
**Why:** Activating makes the workflow run automatically on schedule without any manual action.

### Activate the workflow

1. In the top-right corner of the canvas, find the **activation toggle**
   - It shows **"Inactive"** with a grey toggle switch
2. Click the toggle to switch it to **"Active"** (green)
3. A confirmation dialog may appear — confirm activation

**What activation does:**
- n8n registers the cron schedule with its internal scheduler
- At 8:00 AM every day, n8n automatically starts this workflow
- The workflow runs even if your browser is closed
- The workflow runs even if you are not logged into n8n
- The workflow ONLY runs as long as n8n is running (for local installs)

### Verify activation

After activating:
- The toggle shows green and says **"Active"**
- In the workflows list (dashboard), this workflow shows a green dot
- The workflow appears in the **Executions** list each time it runs

### Monitor with Execution History

The execution history is your observability tool:

1. Click the **clock/history icon** in the left sidebar
2. You see a list of all past executions with:
   - Status: Success ✓ or Error ✗
   - Start time and duration
   - Which workflow ran
3. Click any execution to see the full trace — every node's input/output

### Set up error notifications (optional but recommended)

n8n can notify you if the workflow fails:

1. In the left sidebar, go to **Settings → Workflows**
2. Look for **"Error Workflow"** setting
3. Create a simple workflow that sends you a Telegram message when an error occurs
4. Set that error workflow here

A simple error notification workflow:
```
[Error Trigger] → [Telegram: "⚠️ Daily Briefing failed! Check n8n."]
```

### For local installs — keep n8n running

If you run n8n locally (not cloud), it must be running for scheduled workflows to execute.

**Options to keep n8n running:**
```bash
# Option A: Run in background (Mac/Linux)
n8n start &

# Option B: Use PM2 process manager
npm install -g pm2
pm2 start n8n -- start
pm2 save
pm2 startup   # auto-start on system boot

# Option C: Create a system service (Mac)
# Create a launchd plist and register it
```

---

## 18. Complete Workflow Overview

Here is the complete picture of what you built:

```
┌─────────────────────────────────────────────────────────────────────┐
│                   DAILY MARKET & TECH BRIEFING                      │
│                        n8n Workflow                                 │
└─────────────────────────────────────────────────────────────────────┘

  [1. Daily 8AM Trigger]
  ┌────────────────────┐
  │  Schedule Trigger  │  Cron: 0 8 * * *
  │  Runs every day    │  Timezone: Asia/Kolkata
  │  at 8:00 AM        │
  └─────────┬──────────┘
            │
            ▼
  [2. Fetch Weather]
  ┌────────────────────┐
  │  HTTP Request GET  │  URL: wttr.in/Goa?format=j1
  │                    │  Returns: temp, humidity, wind, desc
  └─────────┬──────────┘
            │
            ▼
  [3. Fetch Bitcoin Price]
  ┌────────────────────┐
  │  HTTP Request GET  │  URL: coingecko.com/api/v3/simple/price
  │                    │  Returns: usd price, 24h change
  └─────────┬──────────┘
            │
            ▼
  [4. Format Message]
  ┌────────────────────┐
  │  Set Node          │  Creates: message (string)
  │                    │  Combines weather + crypto + date
  │                    │  into HTML-formatted Telegram text
  └─────────┬──────────┘
            │
            ▼
  [5. Send Briefing]
  ┌────────────────────┐
  │  Telegram          │  Credential: your bot token
  │  Send Message      │  Chat ID: your chat ID
  │                    │  Parse Mode: HTML
  └────────────────────┘

DATA FLOW:
  Schedule fires → Weather fetched → Crypto fetched →
  Data formatted → Message sent to Telegram ✓
```

### Node Summary Table

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 1 | Daily 8AM Trigger | Schedule Trigger | Start workflow at 8 AM daily |
| 2 | Fetch Weather | HTTP Request | GET weather JSON from wttr.in |
| 3 | Fetch Bitcoin Price | HTTP Request | GET Bitcoin price from CoinGecko |
| 4 | Format Message | Set | Build formatted message string |
| 5 | Send Briefing | Telegram | Deliver message to Telegram chat |

---

## 19. How to Know You're Done

### Checklist

**Setup**
- [ ] n8n is installed and accessible at localhost:5678 (or cloud URL)
- [ ] Telegram bot created via BotFather — token saved
- [ ] Chat ID obtained and saved
- [ ] wttr.in URL tested in browser — returns JSON ✓
- [ ] CoinGecko URL tested in browser — returns JSON ✓

**Workflow**
- [ ] Workflow named "Daily Market & Tech Briefing"
- [ ] Schedule Trigger configured with `0 8 * * *` and correct timezone
- [ ] Fetch Weather node configured with your city URL
- [ ] Fetch Weather node tested — green, returns data ✓
- [ ] Fetch Bitcoin Price node configured with CoinGecko URL
- [ ] Fetch Bitcoin Price node tested — green, returns data ✓
- [ ] Format Message (Set) node configured with the full message expression
- [ ] Format Message tested — shows complete formatted text (no "undefined") ✓
- [ ] Telegram credentials added (bot token)
- [ ] Send Briefing node configured with Chat ID and HTML parse mode
- [ ] Send Briefing node tested — message received on Telegram phone ✓
- [ ] Full workflow test run — all nodes green ✓
- [ ] Message looks correct: date, temp, humidity, wind, Bitcoin price, change ✓
- [ ] Bold formatting renders (not literal `<b>` tags) ✓

**Activation**
- [ ] Workflow saved (no unsaved changes indicator)
- [ ] Workflow activated (green toggle) ✓
- [ ] Execution history shows at least one successful run ✓
- [ ] Received message the next morning at 8 AM ✓ (ultimate confirmation)

**Understanding (answer without looking)**
- [ ] What does the `$('Node Name').item.json` syntax do?
- [ ] What is the difference between "Test step" and "Test workflow"?
- [ ] Why does the cron expression `0 8 * * *` run at 8 AM?
- [ ] What does "Keep Only Set" do in the Set node?
- [ ] What does "Parse Mode: HTML" do in the Telegram node?
- [ ] Why do we pin test data on API nodes?

---

## 20. Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Fetch Weather` returns HTML instead of JSON | Forgot `?format=j1` in URL | Add `?format=j1` at the end of the wttr.in URL |
| `undefined` in message | Wrong JSON path | Open the node output, switch to JSON view, verify the exact field path |
| `Error: 401 Unauthorized` on Telegram | Wrong bot token | Re-check token from BotFather — no spaces, copied exactly |
| `Error: 400 Bad Request` on Telegram | Wrong Chat ID format | Ensure Chat ID is a plain number (no quotes, no spaces) |
| Message shows `<b>text</b>` literally | Parse Mode not set to HTML | In Telegram node, set "Parse Mode" to "HTML" |
| Bot sends message but to wrong chat | Chat ID is someone else's | Get your own Chat ID using `@userinfobot` |
| CoinGecko returns `{}` or 429 error | Rate limit hit | Wait 1 minute (free tier limit). Add error handling node. |
| Workflow runs but no Telegram message | Bot not started | Find your bot in Telegram → click START |
| Schedule never fires | n8n not running at 8 AM | For local: use PM2 to keep n8n running. For cloud: always on. |
| `Error: Cannot read properties of undefined` | API returned unexpected structure | Test the URL in browser — API may be down. Add HTTP error handling. |
| Expressions evaluate to empty string | Referenced node name has typo | Check spelling: `$('Fetch Weather')` must match node name exactly |
| Workflow stuck on "waiting" | Test mode uses manual trigger | In test mode, click "Test workflow" — it won't auto-schedule in test mode |
| Time shows wrong hour | Timezone not set | In Schedule Trigger, set Timezone to `Asia/Kolkata` (or your timezone) |

---

## 21. What Comes Next

**Project 2 (College Deadline & Task Tracker)** builds on the same Trigger→Fetch→Map→Deliver pattern but introduces looping over tabular data. Instead of fetching one API call and formatting one message, you will read a Google Sheet with multiple rows, loop over each row, run JavaScript logic inside a Code node to calculate time remaining, and only alert for urgent deadlines. The `If` node for conditional routing is the new concept — the rest is familiar.

**The pattern you just learned is permanent:**

```
Trigger → Fetch → Map → Deliver
```

This pattern appears in every project in this roadmap:
- Project 3 adds a Webhook trigger instead of Schedule
- Project 4 adds an AI node in the Map step
- Project 5 adds a Redis database in the Map step
- Project 6 adds a vector database in the Fetch step

Everything builds on this foundation. You have now built it once — correctly.

**Three immediate experiments to do before moving on:**

1. **Change the city** in wttr.in to your actual city. Verify the message shows your city name.
2. **Add one more crypto** (Ethereum) by adding another HTTP Request node and extending the message.
3. **Change the schedule** to run at a time 5 minutes from now (temporarily) using a modified cron expression, activate it, and watch it fire automatically.

These three experiments will solidify your understanding of the core mechanics before you encounter more complex patterns in the next project.

---

*n8n Project 1 of 12 | Phase 1 — Canvas & Data Mastery*  
*Estimated completion time: 2–4 hours*  
*Cost: ₹0 — n8n (self-hosted), wttr.in (free), CoinGecko API (free), Telegram (free)*
