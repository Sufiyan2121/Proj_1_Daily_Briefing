# 🗺️ Implementation Plan — Daily Market & Tech Briefing
## n8n Automation | Phase 1 of 12-Project Roadmap

> **Difficulty:** ⭐ Beginner | **Total Time:** 2–4 hours | **Cost:** ₹0 / $0

---

## 👥 Responsibility Key

Every task in this plan is tagged with who owns it:

| Label | Who | What they do |
|-------|-----|--------------|
| 🧑‍💻 **YOU** | Human Developer | Actions only a human can do — clicking in n8n UI, creating Telegram bot, entering credentials, activating the workflow |
| 🤖 **AI** | AI Assistant | Generates code, writes expressions, provides URLs, diagnoses errors, suggests fixes |
| 🤝 **BOTH** | Collaboration | Steps that need AI to provide the content AND you to paste/configure it |

---

## 📊 Master Progress Tracker

Check off each step as you complete it. Update this as you go.

### Phase 0 — Prerequisites & Setup
- [ ] `0.1` Install n8n and open at localhost:5678
- [ ] `0.2` Create Telegram Bot via BotFather, save token
- [ ] `0.3` Get your Telegram Chat ID, save it
- [ ] `0.4` Test both API URLs in browser — confirm JSON returns

### Phase 1 — Build the Core Workflow
- [ ] `1.1` Create and name the workflow in n8n
- [ ] `1.2` Add and configure the Schedule Trigger node
- [ ] `1.3` Add and test the Weather HTTP Request node
- [ ] `1.4` Explore weather JSON structure and pin test data
- [ ] `1.5` Add and test the Bitcoin HTTP Request node
- [ ] `1.6` Add and configure the Set node with the full message template

### Phase 2 — Connect Telegram & Deliver
- [ ] `2.1` Create Telegram credentials in n8n
- [ ] `2.2` Add and test the Telegram Send node — message received on phone

### Phase 3 — Full Test & Verification
- [ ] `3.1` Run full end-to-end workflow test — all 5 nodes green
- [ ] `3.2` Review execution log — confirm success and timing
- [ ] `3.3` Run final completion checklist — all items ticked

### Phase 4 — Activate & Monitor
- [ ] `4.1` Activate the workflow (toggle to Active)
- [ ] `4.2` Set up PM2 to keep n8n running (local installs only)
- [ ] `4.3` Optional: Create error notification workflow
- [ ] `4.4` ⭐ Receive the automated message next morning at 8 AM

**Progress: ___ / 16 steps complete**

---

## Phase 0 — Prerequisites & Setup
**Time:** ~30 minutes | Complete all of this before opening n8n.

---

### Step 0.1 — Install n8n

**Responsibility:** 🧑‍💻 **YOU**
> This requires running commands in your terminal and verifying the browser opens. AI cannot do this for you.

**What to do:**

Choose one option:

**Option A — Local with npm (recommended for learning):**
```bash
node --version       # confirm v18.x or higher
npm install -g n8n   # install n8n globally
n8n start            # start the server
```

**Option B — Docker:**
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8nio/n8n
```

**Option C — n8n Cloud (no install needed):**
Visit https://app.n8n.cloud → Sign up free → Instance opens immediately.

**⚠️ Pitfall:** If port 5678 is blocked, run `lsof -i :5678` on Mac to see what's using it.

**Step Checklist:**
- [ ] Terminal command ran without errors
- [ ] Browser opens at `http://localhost:5678` (or cloud URL)
- [ ] n8n dashboard is visible with an empty canvas
- [ ] Account created (first-time setup)

---

### Step 0.2 — Create a Telegram Bot

**Responsibility:** 🧑‍💻 **YOU**
> Bot creation requires interacting with Telegram on your phone/desktop. AI cannot access your Telegram account.

**What to do:**
1. Open Telegram → search `@BotFather` (blue ✓ checkmark)
2. Send `/start`, then `/newbot`
3. **Bot display name:** `My Daily Briefing`
4. **Bot username:** `myDailyBriefing_bot` *(must end in `bot`; try variations if taken)*
5. BotFather replies with your token — looks like:
   `7234567890:AAFbGcHdIeJfKgLhMiNjOkPlQmRnSoTpUq`
6. Save this token in a text file
7. Search your bot in Telegram → click **Start**

**⚠️ Pitfall:** Skipping the "Start" step is the #1 reason Telegram delivery silently fails.

**Step Checklist:**
- [ ] Bot created via BotFather
- [ ] Bot token saved securely (text file, password manager, etc.)
- [ ] Clicked **Start** on the bot in Telegram

---

### Step 0.3 — Get Your Telegram Chat ID

**Responsibility:** 🧑‍💻 **YOU**
> Your Chat ID is personal to your account. AI cannot retrieve it for you.

**What to do (easiest method):**
1. In Telegram, search `@userinfobot`
2. Send `/start`
3. It replies with your User ID — e.g., `987654321`
4. Save this number

**Alternative (browser method):**
Replace `YOUR_BOT_TOKEN` and paste in browser:
```
https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
```
Send your bot a message, refresh the URL, find `"chat":{"id":XXXXXXXXX}`.

**Step Checklist:**
- [ ] Chat ID obtained (a plain number like `987654321`)
- [ ] Saved alongside the bot token

---

### Step 0.4 — Test the Free APIs in Your Browser

**Responsibility:** 🤝 **BOTH**
> AI provides the correct URLs. You paste them in the browser and confirm they return JSON.

**🤖 AI provides these verified URLs:**

**Weather API:**
```
https://wttr.in/Goa?format=j1
```
*(Replace `Goa` with your city. Use `+` for spaces: `New+Delhi`)*

**Crypto API:**
```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
```

**🧑‍💻 YOU paste each URL in a browser tab and verify the response.**

**Step Checklist:**
- [ ] Weather URL returns a JSON blob (contains `current_condition`, `nearest_area`)
- [ ] Crypto URL returns `{"bitcoin":{"usd":...,"usd_24h_change":...}}`
- [ ] Both confirmed working before building anything

---

## Phase 1 — Build the Core Workflow
**Time:** ~60–90 minutes | Add one node, test it, then move to the next.

---

### Step 1.1 — Create & Name the Workflow

**Responsibility:** 🧑‍💻 **YOU**
> Creating and naming a workflow is a UI action in n8n.

**What to do:**
1. Click **+ New workflow** (top right of n8n dashboard)
2. Click the name **"My workflow"** at the top → rename to: `Daily Market & Tech Briefing`
3. Press Enter → Save: `Cmd+S` / `Ctrl+S`

**Step Checklist:**
- [ ] Workflow created
- [ ] Named `Daily Market & Tech Briefing`
- [ ] Saved (no unsaved-changes indicator)

---

### Step 1.2 — Add the Schedule Trigger Node

**Responsibility:** 🤝 **BOTH**
> AI provides the correct cron expression and timezone. You add the node and configure the fields.

**🧑‍💻 YOU — add the node:**
1. Click the **+** in the center of the canvas
2. Search `Schedule` → click **Schedule Trigger**
3. Rename the node to: `Daily 8AM Trigger`

**🤖 AI provides — configuration values:**

| Field | Value |
|-------|-------|
| Trigger Interval | Cron Expression |
| Cron Expression | `0 8 * * *` |
| Timezone | `Asia/Kolkata` (or your local TZ) |

**Cron breakdown:**
```
0 8 * * *
│ │ │ │ └── Every weekday
│ │ │ └──── Every month
│ │ └────── Every day of month
│ └──────── Hour 8 = 8 AM
└────────── Minute 0 = :00 exactly
```

**Step Checklist:**
- [ ] Schedule Trigger node added to canvas
- [ ] Cron set to `0 8 * * *`
- [ ] Timezone set to your local timezone
- [ ] Node renamed to `Daily 8AM Trigger`
- [ ] Saved

---

### Step 1.3 — Add the Weather HTTP Request Node

**Responsibility:** 🤝 **BOTH**
> AI provides the URL. You add the node, paste the URL, and run the test.

**🧑‍💻 YOU — add and configure:**
1. Hover over right side of `Daily 8AM Trigger` → click **+**
2. Search `HTTP Request` → click it
3. Rename to: `Fetch Weather`
4. Set **Method:** `GET` (default)
5. Set **Authentication:** None (default)

**🤖 AI provides — the URL:**
```
https://wttr.in/Goa?format=j1
```
*(Replace `Goa` with your city)*

**🧑‍💻 YOU — test the node:**
- Click **Test step** (or `Cmd+Enter`)
- Confirm the node turns green

**⚠️ Pitfall:** If the node returns HTML (a weather graphic), `?format=j1` is missing.

**Step Checklist:**
- [ ] HTTP Request node added, connected to Schedule Trigger
- [ ] URL pasted correctly (city name updated)
- [ ] Node renamed to `Fetch Weather`
- [ ] Test step clicked — node turns green ✓
- [ ] Output panel shows JSON with `current_condition` key

---

### Step 1.4 — Explore Weather JSON & Pin Test Data

**Responsibility:** 🤝 **BOTH**
> AI maps the JSON structure so you know which fields to use. You verify them in the output panel and pin the data.

**🤖 AI provides — field path map:**
```
current_condition[0].temp_C               → Temperature (°C)
current_condition[0].humidity             → Humidity (%)
current_condition[0].windspeedKmph        → Wind speed
current_condition[0].FeelsLikeC           → Feels Like temp
current_condition[0].weatherDesc[0].value → Weather description
nearest_area[0].areaName[0].value         → City name
```

**🧑‍💻 YOU — in the output panel:**
1. Click the **JSON** tab in the output panel
2. Locate the fields above and confirm the values match
3. Click the **pin icon (📌)** to pin the test data

**Step Checklist:**
- [ ] JSON tab opened and explored
- [ ] All 6 field paths verified in the actual response
- [ ] Test data pinned (node shows pin icon)

---

### Step 1.5 — Add the Bitcoin HTTP Request Node

**Responsibility:** 🤝 **BOTH**
> AI provides the URL. You add the node and run the test.

**🧑‍💻 YOU — add and configure:**
1. Hover over right side of `Fetch Weather` → click **+**
2. Search `HTTP Request` → click it
3. Rename to: `Fetch Bitcoin Price`
4. **Method:** `GET`, **Authentication:** None

**🤖 AI provides — the URL:**
```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
```

**🧑‍💻 YOU — test and pin:**
- Click **Test step** → confirm green
- Click **pin icon (📌)** to pin output data

**Expected output structure:**
```json
{
  "bitcoin": {
    "usd": 67432,
    "usd_24h_change": 2.3147
  }
}
```

**⚠️ Pitfall:** `429` error = rate limit. Wait 60 seconds and retry.

**Step Checklist:**
- [ ] HTTP Request node added, connected to `Fetch Weather`
- [ ] URL pasted correctly (copy exactly — the `&` symbols matter)
- [ ] Node renamed to `Fetch Bitcoin Price`
- [ ] Test step clicked — node turns green ✓
- [ ] Output shows `bitcoin.usd` and `bitcoin.usd_24h_change`
- [ ] Test data pinned

---

### Step 1.6 — Add the Set Node to Format the Message

**Responsibility:** 🤝 **BOTH**
> This is the most collaborative step. AI writes the full message template with all expressions. You add the node, paste the template, and verify the output.

**🧑‍💻 YOU — add and configure the node structure:**
1. Hover over right side of `Fetch Bitcoin Price` → click **+**
2. Search `Set` → click it
3. Rename to: `Format Message`
4. Toggle **"Keep Only Set"** → **ON**
5. Click **Add Value** → **String**
6. **Name field:** type `message`
7. **Value field:** switch to **Expression mode** (click the `{}` icon)

**🤖 AI provides — the complete message template:**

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

**🧑‍💻 YOU — paste and test:**
- Paste the entire template into the expression value field
- Click **Test step**
- Expand the `message` output and read it carefully

**⚠️ Pitfall:** If `undefined` appears anywhere in the output, the `$('Fetch Weather')` or `$('Fetch Bitcoin Price')` name doesn't exactly match your node name. Node names are case-sensitive.

> 🤖 **If you see errors:** Share the error message with AI — it will diagnose the exact expression that failed and provide a fix.

**Step Checklist:**
- [ ] Set node added and connected to `Fetch Bitcoin Price`
- [ ] Node renamed to `Format Message`
- [ ] "Keep Only Set" toggle is ON
- [ ] Field named `message` created as String type
- [ ] Full template pasted in Expression mode
- [ ] Test step clicked — node turns green ✓
- [ ] Output `message` field contains no `undefined` values
- [ ] Date is formatted correctly (e.g., "Sunday, 11 May 2026")
- [ ] Bitcoin price shows with commas (e.g., `$67,432`)
- [ ] 24h change shows 📈 or 📉 correctly

---

## Phase 2 — Connect Telegram & Deliver
**Time:** ~20–30 minutes

---

### Step 2.1 — Create Telegram Credentials in n8n

**Responsibility:** 🧑‍💻 **YOU**
> Entering your personal bot token into n8n's credentials store is a human action requiring your private token.

**What to do:**
1. Click ≡ menu → **Settings** → **Credentials**
2. Click **+ Add Credential**
3. Search `Telegram` → click **Telegram API**
4. Fill in:
   - **Name:** `Telegram Bot - Daily Briefing`
   - **Access Token:** paste your token from Step 0.2
5. Click **Save** (or **Save and Test**)

**⚠️ Pitfall:** No spaces before/after the token. Token format: `numbers:letters`.

**Step Checklist:**
- [ ] Navigated to Settings → Credentials
- [ ] Telegram API credential created
- [ ] Named `Telegram Bot - Daily Briefing`
- [ ] Bot token pasted (no spaces)
- [ ] Saved — green checkmark on test (if test button available)

---

### Step 2.2 — Add the Telegram Delivery Node

**Responsibility:** 🤝 **BOTH**
> AI specifies the exact configuration. You add the node, fill in your personal Chat ID, and run the test.

**🧑‍💻 YOU — add the node:**
1. Hover over right side of `Format Message` → click **+**
2. Search `Telegram` → click it
3. Rename to: `Send Briefing`

**🤖 AI provides — the exact configuration table:**

| Field | Value |
|-------|-------|
| Credential | `Telegram Bot - Daily Briefing` |
| Resource | `Message` |
| Operation | `Send Message` |
| Chat ID | *Your number from Step 0.3* |
| Text | Expression mode → `{{ $json.message }}` |
| Parse Mode | `HTML` |
| Disable Web Page Preview | ON |

**🧑‍💻 YOU — enter Chat ID and test:**
- Enter your personal Chat ID in the Chat ID field
- Click **Test step**
- Check your phone — the message should arrive within seconds

**⚠️ Pitfall:** If bold text shows as `<b>text</b>` literally, Parse Mode is not set to `HTML`.

> 🤖 **If the message doesn't arrive:** Share the error in n8n with AI — it will diagnose whether the issue is the token, Chat ID, or bot not started.

**Step Checklist:**
- [ ] Telegram node added, connected to `Format Message`
- [ ] Node renamed to `Send Briefing`
- [ ] Credential selected: `Telegram Bot - Daily Briefing`
- [ ] Chat ID entered (your personal number)
- [ ] Text field set to `{{ $json.message }}` in expression mode
- [ ] Parse Mode set to `HTML`
- [ ] Test step clicked — node turns green ✓
- [ ] ⭐ Message received on Telegram phone
- [ ] Date is correct and readable
- [ ] Temperature shows a number
- [ ] Bitcoin price shows with commas
- [ ] Bold formatting renders correctly (not literal tags)

---

## Phase 3 — Full Test & Verification
**Time:** ~15 minutes

---

### Step 3.1 — Run the Full End-to-End Workflow Test

**Responsibility:** 🧑‍💻 **YOU**
> Running a workflow test is a UI action.

**What to do:**
1. Save: `Cmd+S`
2. Click **"Test workflow"** button (top of canvas)
3. Watch nodes highlight left to right as they execute
4. All 5 nodes should turn green

**Step Checklist:**
- [ ] Workflow saved before test
- [ ] "Test workflow" clicked
- [ ] Node 1 — `Daily 8AM Trigger` — green ✓
- [ ] Node 2 — `Fetch Weather` — green ✓
- [ ] Node 3 — `Fetch Bitcoin Price` — green ✓
- [ ] Node 4 — `Format Message` — green ✓
- [ ] Node 5 — `Send Briefing` — green ✓
- [ ] Second Telegram message received on phone during test

> 🤖 **If any node turns red:** Share the error with AI. It will identify the root cause and provide a specific fix.

---

### Step 3.2 — Review the Execution Log

**Responsibility:** 🧑‍💻 **YOU**
> Reading the execution log is a UI action in n8n.

**What to do:**
1. Click the ⏱ clock/history icon in the left sidebar
2. Click the most recent execution entry
3. Click any node in the log to inspect its Input and Output

**Step Checklist:**
- [ ] Execution log opened
- [ ] Most recent run shows **Success** status
- [ ] All 5 nodes listed as succeeded
- [ ] Total execution time is under 15 seconds
- [ ] Input and Output data visible per node when clicked

---

### Step 3.3 — Final Completion Checklist

**Responsibility:** 🧑‍💻 **YOU**
> Self-review to confirm everything is correct before going live.

Run through every item before activating:

**Setup:**
- [ ] n8n is running and accessible
- [ ] Telegram bot token is saved
- [ ] Chat ID is saved
- [ ] Weather API URL confirmed working in browser
- [ ] Crypto API URL confirmed working in browser

**Nodes:**
- [ ] Schedule Trigger: `0 8 * * *` and correct timezone
- [ ] `Fetch Weather`: city URL correct, tested green
- [ ] `Fetch Bitcoin Price`: CoinGecko URL correct, tested green
- [ ] `Format Message`: all values populated, no `undefined`
- [ ] `Send Briefing`: credentials, Chat ID, Parse Mode = HTML — tested green

**Message Quality:**
- [ ] Date is correct and human-readable
- [ ] Temperature and weather description showing
- [ ] Bitcoin price formatted with commas
- [ ] 24h change shows correct emoji (📈/📉) and sign
- [ ] Bold text renders (not literal `<b>` tags)
- [ ] Full workflow test run — all 5 nodes green

---

## Phase 4 — Activate & Monitor
**Time:** ~10 minutes

---

### Step 4.1 — Activate the Workflow

**Responsibility:** 🧑‍💻 **YOU**
> Clicking the Active toggle is a UI action.

**What to do:**
1. Top-right corner of canvas → find the **Inactive** grey toggle
2. Click it → it turns **Active** (green)
3. Confirm in the dialog if prompted

**Step Checklist:**
- [ ] Toggle shows **Active** in green
- [ ] Workflow shows green dot in the dashboard list

---

### Step 4.2 — Keep n8n Running (Local Installs Only)

**Responsibility:** 🤝 **BOTH**
> AI provides the PM2 commands. You run them in your terminal.

> Skip this step if you're using n8n Cloud — it runs 24/7 automatically.

**🤖 AI provides — PM2 setup commands:**
```bash
npm install -g pm2          # install PM2 process manager
pm2 start n8n -- start      # start n8n under PM2
pm2 save                    # save the process list
pm2 startup                 # auto-restart n8n on system reboot
```

**🧑‍💻 YOU — run each command in terminal.**

**Step Checklist:**
- [ ] PM2 installed globally
- [ ] n8n started under PM2 (`pm2 start n8n -- start`)
- [ ] Process list saved (`pm2 save`)
- [ ] Startup hook configured (`pm2 startup`)
- [ ] Confirmed: `pm2 list` shows n8n as **online**

---

### Step 4.3 — Set Up Error Notifications (Optional but Recommended)

**Responsibility:** 🤝 **BOTH**
> AI designs the error workflow structure. You build it in n8n.

**🤖 AI provides — the error workflow design:**
```
[Error Trigger] → [Telegram: Send Message]
Text: "⚠️ Daily Briefing failed! Check n8n execution log."
```

**🧑‍💻 YOU — build it:**
1. Create a new workflow named `Error Handler`
2. Add an **Error Trigger** node
3. Add a **Telegram** node (same credential, same Chat ID)
4. Set the text to the message above
5. Activate this workflow
6. In the **main workflow** → Settings → set **Error Workflow** = `Error Handler`

**Step Checklist:**
- [ ] `Error Handler` workflow created
- [ ] Error Trigger node added
- [ ] Telegram node added with alert message
- [ ] `Error Handler` activated
- [ ] Main workflow's Error Workflow setting updated

---

### Step 4.4 — Ultimate Verification (Next Morning)

**Responsibility:** 🧑‍💻 **YOU**
> This is the final real-world test — you simply wait and check your phone.

**What to do:** Nothing. Wait until 8:00 AM tomorrow.

At 8:05 AM, check your Telegram:
- ✅ Briefing arrived automatically → **Project is complete** 🎉
- ❌ No message → Check n8n execution log and share the error with AI

**Final Step Checklist:**
- [ ] ⭐ Automated briefing received the next morning at 8:00 AM
- [ ] Execution history shows a scheduled (not manual) run
- [ ] Message content is correct

---

## 📈 Optional Extensions (After Core Works)

All extensions follow the same pattern: **🤖 AI writes the code/URL** → **🧑‍💻 YOU adds the node and pastes it**.

| Extension | Effort | 🤖 AI does | 🧑‍💻 You do |
|-----------|--------|-----------|------------|
| Add Ethereum price | 5 min | Provides CoinGecko ETH URL + template addition | Adds HTTP node, extends Set template |
| Add weather forecast | 5 min | Provides field path for tomorrow's max temp | Adds fields to the message |
| Add motivational quote | 10 min | Provides quotable.io URL + template | Adds HTTP node, extends message |
| Add Gold price | 15 min | Provides goldapi.io URL + auth instructions | Adds HTTP node, sets up API key |
| Send to Telegram group | 5 min | Explains group Chat ID format | Adds bot to group, updates Chat ID |
| Change schedule time | 2 min | Provides new cron expression | Updates cron in Schedule Trigger |

---

## 🔧 Common Errors — Who Fixes It

| Symptom | 🧑‍💻 You check | 🤖 AI helps with |
|---------|----------------|-----------------|
| `Fetch Weather` returns HTML | Verify `?format=j1` in URL | Confirms correct URL format |
| `undefined` in message | Check node name spelling in expressions | Diagnoses exact broken expression |
| `401 Unauthorized` (Telegram) | Re-copy token from BotFather | Explains token format requirements |
| `400 Bad Request` (Telegram) | Confirm Chat ID is a plain number | Explains Chat ID format rules |
| Bold shows as `<b>text</b>` | Set Parse Mode = HTML | Explains HTML vs Markdown mode |
| `429` from CoinGecko | Wait 60 seconds | Suggests retry strategy or fallback API |
| No message on Telegram | Click START on your bot | Explains the bot activation requirement |
| Workflow never fires at 8 AM | Check if n8n is running | Provides PM2 setup commands |
| `Cannot read properties of undefined` | Test API URL in browser | Diagnoses API structure change |

---

*n8n Project 1 of 12 | Phase 1 — Canvas and Data Mastery*
*Estimated completion: 2–4 hours | Cost: ₹0*
