# 📘 Detailed Guide — Phase 0: Prerequisites & Setup

> Before you touch n8n, every item in this phase must be complete.
> Think of this as laying the foundation — skipping any step will cause failures later that are hard to trace back.

---

## Step 0.1 — Install n8n

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
n8n is the automation engine. Every node you build, every API call you make, every scheduled trigger — it all runs inside n8n. Without it running, nothing works. This step gets the engine started.

### WHAT n8n actually is
n8n is a Node.js application that runs a local web server on port 5678. When you open your browser at `http://localhost:5678`, you are connecting to that local server. The visual canvas where you drag and drop nodes is just a web interface talking to that server. All your workflow logic is stored and executed server-side.

### HOW to do it — Option A (Recommended: Local via npm)

**Prerequisite check first:**
```bash
node --version
```
You need to see `v18.x.x` or higher. If you see v16 or lower, update Node.js at https://nodejs.org before continuing.

```bash
# Install n8n globally on your system
npm install -g n8n
```
This downloads n8n and makes the `n8n` command available everywhere in your terminal. It may take 2-5 minutes.

```bash
# Start n8n
n8n start
```
Your terminal will show several lines of output ending with something like:
```
Editor is now accessible via:
http://localhost:5678/
```

**Do not close the terminal.** n8n runs as long as this terminal window is open.

### HOW to do it — Option B (Docker)
Use this if you already have Docker installed and prefer containers:
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  docker.n8nio/n8n
```
The `-v` flag saves your workflows to your home folder so they persist between container restarts.

### HOW to do it — Option C (n8n Cloud)
Visit https://app.n8n.cloud and sign up for a free account. n8n runs on their servers — no terminal, no installation. The downside: free tier has execution limits. For learning, it works fine.

### WHAT YOU WILL SEE when it works
Open your browser and go to `http://localhost:5678`. You will see a login/signup screen. Create an account (just email + password — this is a local account, no verification needed). After logging in, you land on the **dashboard** — a dark-background screen with a top bar, a left sidebar with icons, and a main area that shows "Create your first workflow."

### WHAT WRONG LOOKS LIKE
- `command not found: n8n` → npm install didn't complete. Re-run it.
- Browser shows "This site can't be reached" → n8n isn't running. Check your terminal — it may have an error.
- Port conflict error in terminal → Something else uses port 5678. Run `lsof -i :5678` on Mac to find and kill it.

### ✅ CHECKLIST — Step 0.1
- [ ] `node --version` shows v18+
- [ ] `npm install -g n8n` completed without errors
- [ ] `n8n start` is running (terminal shows localhost:5678)
- [ ] Browser opens at `http://localhost:5678`
- [ ] n8n dashboard is visible after login

---

## Step 0.2 — Create a Telegram Bot

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
n8n needs to send messages to your Telegram account. To do that it needs to be authenticated as a "bot" — an automated account in Telegram's system. BotFather is Telegram's official tool for creating bots. The token you get is like a password that n8n will use to send messages on your behalf.

### WHAT a Telegram Bot actually is
A bot is a special Telegram account controlled by software, not a human. When you send a message to your bot or tell n8n to send a message via your bot, Telegram's servers act as the middleman. Your bot token is a unique string that authenticates your bot. Anyone with your token can send messages as your bot — so keep it private.

### HOW to do it — step by step

**Step 1: Open BotFather**
- Open Telegram on your phone or desktop app
- In the search bar, type `@BotFather`
- You will see a result with a blue verified checkmark ✓ — click it
- This is Telegram's official bot management account

**Step 2: Start and create**
- Type `/start` and send it. BotFather replies with a list of commands.
- Type `/newbot` and send it.

**Step 3: Name your bot**
BotFather asks: *"Alright, a new bot. How are we going to call it? Please choose a name for your bot."*
- This is the **display name** — what people see in their chat list
- Type: `My Daily Briefing` and send

**Step 4: Set the username**
BotFather asks: *"Good. Now let's choose a username for your bot. It must end in `bot`."*
- This is the unique `@handle` — like a Twitter handle
- Type: `myDailyBriefing_bot` (or any variation ending in `bot`)
- If it says "Sorry, this username is already taken", try: `DailyBriefing2025_bot` or add your name

**Step 5: Save your token**
BotFather replies with a message containing:
```
Done! Congratulations on your new bot. You will find it at t.me/myDailyBriefing_bot.
Use this token to access the HTTP API:
7234567890:AAFbGcHdIeJfKgLhMiNjOkPlQmRnSoTpUq
```
**The long string after the colon on the last line is your bot token.**
- Copy it completely
- Paste it into a text file on your computer (something like `project_keys.txt`)
- Do NOT share it with anyone

**Step 6: Start a conversation with your bot**
- In Telegram search, find your bot by its username (e.g., `@myDailyBriefing_bot`)
- Open it and click the **Start** button (or send `/start`)
- This is mandatory — a bot cannot send you messages until you've initiated a conversation with it first. This is a Telegram security rule.

### WHAT WRONG LOOKS LIKE
- Username already taken → just add numbers or your name
- Forgot to click Start on the bot → workflow will run but no message arrives, no error shown
- Token copied with a leading space → authentication will fail silently

### ✅ CHECKLIST — Step 0.2
- [ ] Opened @BotFather in Telegram (verified checkmark)
- [ ] Sent `/newbot` and completed the setup
- [ ] Bot display name set to `My Daily Briefing`
- [ ] Bot username set (ends in `bot`)
- [ ] Token copied and saved to a text file
- [ ] Found your bot in Telegram and clicked **Start**

---

## Step 0.3 — Get Your Telegram Chat ID

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
A Telegram bot can send messages to any chat it's part of — your personal chat, a group, a channel. The Chat ID is the unique number that tells the bot exactly WHERE to send the message. Without it, the bot has no destination.

### WHAT a Chat ID is
Every Telegram chat has a unique numeric ID assigned by Telegram. For personal chats (direct messages), it's a positive integer like `987654321`. For groups, it's a negative integer like `-1001234567890`. Your personal chat ID is the same as your Telegram User ID.

### HOW to do it — Method A (Easiest)
1. In Telegram, search for `@userinfobot`
2. Open it and send `/start`
3. It immediately replies with your account info, including your **Id** field
4. The number next to **Id:** is your Chat ID
5. Copy it and save it in the same text file as your bot token

### HOW to do it — Method B (Via browser)
This method is useful if @userinfobot isn't available in your region:
1. In your browser address bar, paste this URL — replacing `YOUR_BOT_TOKEN` with your actual token:
   ```
   https://api.telegram.org/botYOUR_BOT_TOKEN/getUpdates
   ```
2. If the page shows `{"ok":true,"result":[]}` (empty result), go to Telegram and send any message to your bot first
3. Refresh the browser page
4. You'll see JSON. Look for this structure:
   ```json
   "chat": {
     "id": 987654321,
     "first_name": "Your Name",
     "type": "private"
   }
   ```
5. The number after `"id":` is your Chat ID

### WHAT WRONG LOOKS LIKE
- `getUpdates` returns empty `[]` → You haven't sent a message to your bot yet. Go to Telegram, send `/start` to your bot, then refresh.
- You use a group Chat ID for a personal message → The message goes to the group instead of you

### ✅ CHECKLIST — Step 0.3
- [ ] Chat ID obtained (a number like `987654321`)
- [ ] Saved in your text file alongside the bot token

---

## Step 0.4 — Test Both APIs in Your Browser

### 🤝 WHO DOES THIS: Both (AI provides URLs, You verify in browser)

### WHY this step exists
Before building a single node in n8n, you need to confirm that the external APIs are alive, returning the expected data structure, and accessible from your network. If you skip this and an API is down or returns unexpected data, you'll waste 30 minutes debugging n8n when the problem was the API all along. Testing in the browser isolates the API from n8n completely.

### WHAT these APIs are

**API 1 — wttr.in (Weather)**
This is a public weather service that accepts a city name in the URL and returns structured JSON. It requires no account, no API key, and has no strict rate limits. The `?format=j1` parameter is critical — without it, the service returns an HTML weather graphic instead of JSON.

**API 2 — CoinGecko (Bitcoin Price)**
CoinGecko is one of the largest crypto data providers. Their free tier allows 10-15 requests per minute — more than enough for a daily workflow. No account or API key required.

### HOW to do it

**Test Weather API:**
Open a new browser tab and paste exactly:
```
https://wttr.in/Goa?format=j1
```
Replace `Goa` with your actual city. For cities with spaces, use `+`: `New+Delhi`, `Los+Angeles`.

You should see a large block of JSON starting with:
```json
{
  "current_condition": [...],
  "nearest_area": [...],
  "weather": [...]
}
```

**Test Crypto API:**
Open another browser tab and paste:
```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
```

You should see:
```json
{
  "bitcoin": {
    "usd": 67432,
    "usd_24h_change": 2.3147
  }
}
```

### WHAT WRONG LOOKS LIKE
- **Weather returns an ASCII art graphic** → You forgot `?format=j1`. The URL must end with exactly `?format=j1`
- **Weather returns `Unknown location`** → City name is wrong. Try a nearby major city
- **CoinGecko returns `{"status":{"error_code":429}}`** → Rate limit. Wait 60 seconds and refresh
- **Either URL shows "This site can't be reached"** → Your internet connection or DNS is blocking it. Try on mobile data to confirm

### WHAT TO NOTE FOR LATER
While the weather API is open in your browser, look at the JSON and find:
- What does `current_condition[0].temp_C` say right now? Is it your actual temperature?
- What does `nearest_area[0].areaName[0].value` say? Is it your city?

This confirms the data is real and correct before you build around it.

### ✅ CHECKLIST — Step 0.4
- [ ] Weather URL opened in browser — returns JSON (not HTML/graphic)
- [ ] `current_condition` array visible in weather JSON
- [ ] Temperature field shows a realistic number for your city
- [ ] City name in `nearest_area` matches your actual city
- [ ] CoinGecko URL opened in browser — returns `bitcoin.usd` number
- [ ] Both APIs working before moving to Phase 1

---

## Phase 0 Complete ✅

You now have:
- n8n running and accessible at `localhost:5678`
- A Telegram bot token saved
- Your Telegram Chat ID saved
- Both APIs confirmed working

**Move to Phase 1 only when all 4 checklists above are fully ticked.**
