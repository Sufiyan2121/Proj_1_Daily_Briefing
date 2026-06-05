# 📘 Detailed Guide — Phases 2, 3 & 4

---

# Phase 2 — Connect Telegram & Deliver

> This phase takes the formatted message from Phase 1 and actually delivers it to your Telegram phone. Two steps: set up your credentials, then add the delivery node.

---

## Step 2.1 — Create Telegram Credentials in n8n

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
n8n needs your bot token to communicate with Telegram's API. But you should never paste sensitive tokens directly inside a node's configuration — if you share the workflow file, the token would be exposed. Instead, n8n has a **Credentials** system: a secure, encrypted store for sensitive values. You configure your token once in Credentials, then any node can reference it by name. The token is encrypted at rest in your n8n database.

### WHAT "credentials" means in n8n
Think of credentials like a password manager entry. You store `name = "Telegram Bot - Daily Briefing"` and `token = your_actual_token` in the credentials store. When the Telegram node runs, it looks up that credential by name and uses the token — but the token itself is never visible in the workflow JSON or the canvas.

### HOW to navigate to Credentials
There are two ways to reach the credentials screen:

**Method A — Via the menu:**
1. Click the hamburger menu icon ≡ in the top-left corner of n8n
2. Click **"Settings"** in the dropdown
3. In the settings sidebar, click **"Credentials"**

**Method B — Via the left sidebar:**
1. Look at the icons on the left sidebar
2. Find the key icon 🔑 — click it
3. This takes you directly to the Credentials page

### HOW to create the Telegram credential
1. On the Credentials page, click **"+ Add credential"** (or **"New credential"**)
2. A search box appears — type: `Telegram`
3. You'll see **"Telegram API"** — click it
4. A form appears with these fields:

**Name field (at the top):**
- Clear the default name and type: `Telegram Bot - Daily Briefing`
- This name is how the Telegram node will find this credential

**Access Token field:**
- This is where your bot token goes
- Open the text file where you saved your token in Step 0.2
- Copy the token carefully
- Paste it into the Access Token field
- Double-check: no spaces before the first digit, no spaces after the last letter
- The token format is: `numbers:letters` — e.g., `7234567890:AAFbGcHdIeJfKgLhMiNjOkPlQmRnSoTpUq`

5. Click **"Save"** at the bottom (or **"Save and Test"** if available)

### WHAT "Save and Test" does
If n8n shows a "Save and Test" button, click it. n8n will make a real API call to `https://api.telegram.org/bot{your_token}/getMe` and verify that the token is valid. If successful, you'll see a green checkmark and a success message showing your bot's name. If it fails, the token has a problem.

### WHAT WRONG LOOKS LIKE
- **"Save and Test" shows an error** → Token is wrong. Common causes:
  - You copied only part of the token
  - There's a space at the beginning or end
  - The token has expired (rare, but possible if you reset it via BotFather)
- **Can't find the Credentials section** → Try the left sidebar key icon instead of the menu
- **Credential saves but no test button** → That's fine — you'll verify it works when you test the Telegram node

### ✅ CHECKLIST — Step 2.1
- [ ] Navigated to Settings → Credentials (or via key icon)
- [ ] Clicked "+ Add credential"
- [ ] Selected "Telegram API" from the search
- [ ] Name set to `Telegram Bot - Daily Briefing`
- [ ] Bot token pasted into "Access Token" field (no spaces)
- [ ] Saved successfully
- [ ] Green checkmark on test (if test button was available)

---

## Step 2.2 — Add the Telegram Delivery Node

### 🤝 WHO DOES THIS: Both (You configure, AI provides exact settings, You enter your Chat ID)

### WHY this step exists
This is the final node — the **Deliver** step in the Trigger→Fetch→Map→Deliver pattern. The Telegram node takes the `message` string produced by the Set node and sends it via Telegram's API to your specified chat. This is what makes the message actually appear on your phone.

### HOW n8n's Telegram node works internally
Under the hood, the Telegram node calls this API endpoint:
```
POST https://api.telegram.org/bot{token}/sendMessage
```
With a body like:
```json
{
  "chat_id": 987654321,
  "text": "Your formatted message here",
  "parse_mode": "HTML"
}
```
n8n handles all of this automatically — you just fill in the UI fields.

### HOW to add the node
1. Hover over right side of `Format Message` → click **+**
2. Search: `Telegram` → click **"Telegram"**
3. Rename to: `Send Briefing`

### HOW to configure every field

The Telegram node has many fields. Configure each one exactly as follows:

**Credential field:**
- Click the dropdown showing "Select credential..."
- You'll see `Telegram Bot - Daily Briefing` in the list (the one you just created)
- Click it to select it

**Resource field:**
- Should already show `Message` — leave it
- "Resource" determines what type of Telegram object you're working with. We're sending a message, so it's Message.

**Operation field:**
- Should already show `Send Message` — leave it
- If it doesn't, click the dropdown and select "Send Message"

**Chat ID field:**
- This is where your personal Chat ID goes
- Open your text file from Step 0.3
- Type (or paste) your Chat ID — just the number, no quotes, no spaces
- Example: `987654321`
- This tells Telegram which conversation to deliver the message to

**Text field:**
- This is where the message content goes
- By default it's a static text field (you'd type a fixed message)
- You need to switch it to Expression mode so it pulls from the previous node
- Look for a small `{}` icon or a toggle labeled "Expression" next to the field — click it
- Once in expression mode, type: `{{ $json.message }}`
- This references the `message` field from the `Format Message` Set node (which is now the current `$json`)

**Parse Mode field:**
- Find the "Additional Options" section or scroll down to find "Parse Mode"
- Set it to: `HTML`
- This is critical. Without it, the `<b>bold</b>` tags in your message will show up as literal text `<b>bold</b>` instead of **bold** formatting. Telegram needs to know the text contains HTML.

**Disable Web Page Preview (optional):**
- If your message contains any URLs, Telegram will generate a preview card below the message
- Toggle "Disable Web Page Preview" to ON to prevent this
- This keeps the message clean

### TEST THE NODE NOW

1. Click **"Test step"**
2. The node will turn green and — this is the exciting part — **your Telegram phone will buzz**
3. Open your Telegram app and check the conversation with your bot

**On your phone, you should see a message like:**
```
🌅 Good morning! Daily Briefing — Sunday, 11 May 2026

─────────────────────────

🌡️ Weather — Goa
🌡️ Temperature: 31°C
☁️ Conditions: Partly Cloudy
💧 Humidity: 74%
🌬️ Wind: 18 km/h
🤔 Feels Like: 36°C

─────────────────────────

₿ Crypto Update
💰 Bitcoin: $67,432 USD
📈 24h Change: 📈 +2.32%

─────────────────────────
Have a great day! 🚀
```

### VERIFYING EVERY ELEMENT in the message

Go through each line on your phone:
- **Date line** — Does it show today's actual date? Is it formatted as "Sunday, 11 May 2026" (not raw numbers)?
- **City name** — Does it show your city?
- **Temperature** — Is it a realistic number for your location right now? (If it's 2°C in Goa something is wrong)
- **Weather description** — Is it a real description like "Partly Cloudy" or "Clear"? Not `undefined`?
- **Humidity and Wind** — Are they numbers?
- **Bitcoin price** — Does it have commas? Is it in the range of realistic Bitcoin prices?
- **24h change** — Does it show 📈 or 📉? Is the percentage a 1-2 decimal number?
- **Bold text** — Does the city name appear **bold** in Telegram? If you see `<b>Goa</b>` literally, Parse Mode is wrong

### WHAT WRONG LOOKS LIKE

**"No message arrived on phone"**
Most common causes (check in this order):
1. You never clicked Start on your bot in Telegram → go to Telegram, find your bot, click Start
2. Chat ID is wrong → double-check the number from Step 0.3
3. Bot token is wrong → the credential test would have caught this; re-check

**"Node turns red with 400 error"**
- Chat ID is formatted incorrectly — make sure it's just a number like `987654321` with no quotes or spaces

**"Node turns red with 401 error"**
- Bot token is invalid — re-copy it from BotFather and update the credential

**"`<b>text</b>` shows literally"**
- Parse Mode is not set to HTML — update it in the Telegram node settings

**"Temperature shows `undefined`"**
- The `Format Message` Set node has a broken expression — go back and re-test it

> 🤖 **If you get any error:** Share the exact error message (the red text from the node) with AI. AI will immediately identify which configuration field is wrong and what the correct value should be.

### ✅ CHECKLIST — Step 2.2
- [ ] Telegram node added, connected to `Format Message`
- [ ] Node renamed to `Send Briefing`
- [ ] Credential: `Telegram Bot - Daily Briefing` selected
- [ ] Resource: `Message`
- [ ] Operation: `Send Message`
- [ ] Chat ID: your personal number entered (no quotes/spaces)
- [ ] Text field: in expression mode, shows `{{ $json.message }}`
- [ ] Parse Mode: set to `HTML`
- [ ] Disable Web Page Preview: ON
- [ ] Test step clicked — node turns GREEN
- [ ] ⭐ Message received on Telegram phone
- [ ] Date is correct and readable
- [ ] City name is correct
- [ ] Temperature is a real number
- [ ] Bitcoin price shows with commas
- [ ] 24h shows 📈 or 📉 with decimal
- [ ] Bold text RENDERS (not literal `<b>` tags)

---

# Phase 3 — Full Test & Verification

> Individual node tests verify each node in isolation. This phase tests all 5 nodes running together as a chain — catching any issues that only appear when data flows from node to node.

---

## Step 3.1 — Run the Full End-to-End Workflow Test

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step matters
When you tested each node individually using "Test step", n8n ran only that one node using pinned data from upstream. A full "Test workflow" runs every node in sequence, with real data flowing through each connection. This is the only way to confirm the complete chain works.

### HOW to run the full test
1. Save the workflow: `Cmd+S` / `Ctrl+S`
2. Look at the top of the canvas — find the **"Test workflow"** button (sometimes labeled "Execute Workflow")
3. Click it
4. Watch the canvas: each node will highlight in sequence as it executes
   - A spinning indicator shows while the node is running
   - Green ✓ = that node succeeded
   - Red ✗ = that node failed (click it to see the error)
5. Data flows left to right — you can visually see the workflow executing

### WHAT TO WATCH FOR during execution
- Each node should turn green within 1-3 seconds
- The total execution from trigger to Telegram should take under 15 seconds
- You should receive another Telegram message (this is expected — the test runs the whole workflow including delivery)

### WHAT WRONG LOOKS LIKE
- **One node turns red** — Click that node. The error details show in the panel. Share it with AI for diagnosis.
- **All nodes green but no Telegram message** — The Telegram node may have a silent failure. Check its output by clicking on it and reading the Output tab.
- **Execution takes longer than 30 seconds** — One API is slow to respond. Usually resolves itself. If it keeps happening, add a timeout to the HTTP Request node.

### ✅ CHECKLIST — Step 3.1
- [ ] Workflow saved before running test
- [ ] "Test workflow" button clicked
- [ ] Node 1 `Daily 8AM Trigger` → GREEN ✓
- [ ] Node 2 `Fetch Weather` → GREEN ✓
- [ ] Node 3 `Fetch Bitcoin Price` → GREEN ✓
- [ ] Node 4 `Format Message` → GREEN ✓
- [ ] Node 5 `Send Briefing` → GREEN ✓
- [ ] Total execution time shown — under 15 seconds
- [ ] Second test message received on Telegram phone

---

## Step 3.2 — Review the Execution Log

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
The execution log is n8n's monitoring tool. It records every time the workflow ran — whether triggered by schedule, manual test, or error. Learning to read it now is important because once the workflow is automated, you'll check this log to confirm it ran successfully each morning.

### HOW to open it
1. Look at the left sidebar of n8n
2. Find the clock/history icon ⏱ (usually the third or fourth icon down)
3. Click it — the Execution Log panel opens

### WHAT you see in the log
Each row in the log represents one workflow execution:
- **Status badge**: Green "Success" or Red "Error"
- **Workflow name**: Confirms which workflow ran
- **Start time**: When did it start?
- **Duration**: How long did it take?

### HOW to inspect an execution
1. Click any row in the log
2. You'll see the workflow canvas with each node showing its status for that run
3. Click any individual node → it shows two tabs:
   - **Input** — what data entered that node
   - **Output** — what data came out of that node
4. This is how you trace data through the entire workflow

### WHAT TO VERIFY in the log
- The most recent execution shows **"Success"**
- Duration is under 15 seconds
- Clicking the execution shows all 5 nodes as successful

### ✅ CHECKLIST — Step 3.2
- [ ] Execution log opened (left sidebar clock icon)
- [ ] Most recent entry shows "Success" status
- [ ] Duration is under 15 seconds
- [ ] All 5 nodes show success when you click into the execution
- [ ] Input and Output data visible per node

---

## Step 3.3 — Final Completion Checklist

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
This is a self-review gate before you activate the workflow for production. Activating a broken workflow means it runs at 8 AM every day and silently fails. Running through this list ensures you're activating something that's confirmed working.

**Complete every item before moving to Phase 4:**

**Setup:**
- [ ] n8n is running and accessible
- [ ] Bot token saved securely and entered in n8n credentials
- [ ] Chat ID saved and entered in Telegram node
- [ ] wttr.in URL returns JSON in browser
- [ ] CoinGecko URL returns JSON in browser

**Nodes — individual tests:**
- [ ] `Daily 8AM Trigger`: cron `0 8 * * *`, timezone correct
- [ ] `Fetch Weather`: your city URL, tested green, data pinned
- [ ] `Fetch Bitcoin Price`: CoinGecko URL, tested green, data pinned
- [ ] `Format Message`: all values populated, no `undefined`, Set to Keep Only
- [ ] `Send Briefing`: credentials selected, Chat ID set, Parse Mode HTML, tested green

**Message quality:**
- [ ] Date is correct and human-readable (not ISO format)
- [ ] Temperature shows a realistic number
- [ ] Weather description shows (not undefined)
- [ ] Bitcoin price has commas ($67,432 not $67432)
- [ ] 24h shows correct emoji and sign
- [ ] Bold text renders in Telegram (not literal `<b>` tags)

**Full test:**
- [ ] "Test workflow" ran — all 5 nodes green
- [ ] Test message received on phone during full run
- [ ] Execution log shows Success

---

# Phase 4 — Activate & Monitor

> Activation makes the workflow run automatically without any manual action. This is the "go live" step.

---

## Step 4.1 — Activate the Workflow

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
A workflow in n8n can exist in two states: **Inactive** (it only runs when you manually test it) or **Active** (it runs automatically according to its trigger — in our case, every day at 8 AM). The workflow is inactive by default. Flipping the toggle registers the cron schedule with n8n's scheduler.

### HOW to activate

1. Look at the top-right corner of the n8n canvas
2. You'll see a toggle switch showing **"Inactive"** with a grey color
3. Click the toggle
4. It switches to **"Active"** with a green color
5. A confirmation dialog may appear — confirm

### WHAT HAPPENS when you activate
- n8n registers `0 8 * * *` in its internal cron scheduler
- Every morning at 8:00 AM (your timezone), n8n automatically starts the workflow
- This happens even with your browser closed
- This happens even if you're logged out of n8n
- **This does NOT happen if n8n itself isn't running** (important for local installs — see Step 4.2)

### WHAT YOU SEE after activation
- Toggle shows green and says "Active"
- In the workflows dashboard, this workflow shows a green dot next to its name

### ✅ CHECKLIST — Step 4.1
- [ ] Toggle clicked — shows "Active" in green
- [ ] Green dot visible on workflow in dashboard

---

## Step 4.2 — Keep n8n Running (Local Installs Only)

### 🤝 WHO DOES THIS: Both (AI provides commands, You run them in terminal)

### WHY this step exists
If you're running n8n locally (`n8n start` in terminal), the scheduled trigger only fires while n8n is running. If you close your terminal, restart your computer, or n8n crashes overnight, the 8 AM trigger will not fire.

**PM2** is a production-grade process manager for Node.js. It keeps n8n running as a background process, automatically restarts it if it crashes, and can be configured to start n8n automatically when your computer boots.

> **Skip this step entirely if you're using n8n Cloud.** Cloud instances run 24/7 on n8n's servers.

### HOW to set up PM2 (🤖 AI provides these commands, 🧑‍💻 You run them)

```bash
# 1. Install PM2 globally
npm install -g pm2

# 2. Start n8n under PM2 management
pm2 start n8n -- start

# 3. Save the process list so PM2 remembers it
pm2 save

# 4. Configure PM2 to auto-start on system reboot
pm2 startup
# This command outputs another command — copy and run it too
```

**After setup, verify n8n is running under PM2:**
```bash
pm2 list
```
You should see a table with `n8n` in the Name column, `online` in the Status column.

**Useful PM2 commands:**
```bash
pm2 logs n8n       # see n8n logs
pm2 restart n8n    # restart n8n
pm2 stop n8n       # stop n8n
pm2 delete n8n     # remove from PM2 (stops auto-management)
```

### ✅ CHECKLIST — Step 4.2
- [ ] PM2 installed globally
- [ ] `pm2 start n8n -- start` ran successfully
- [ ] `pm2 save` ran
- [ ] `pm2 startup` ran (and its output command also ran)
- [ ] `pm2 list` shows n8n as **online**

---

## Step 4.3 — Set Up Error Notifications (Optional)

### 🤝 WHO DOES THIS: Both (AI designs it, You build it in n8n)

### WHY this step exists
If an API goes down at 8 AM (wttr.in is occasionally offline, CoinGecko has rate limits), your workflow will fail silently — you won't get your briefing and you won't know why. An error notification workflow sends you a Telegram alert the moment the main workflow fails. This turns your automation from "fire and forget" into a monitored system.

### HOW to build the error workflow

**Step 1: Create a new workflow**
- Click `+` New workflow from the dashboard
- Name it: `Error Handler`

**Step 2: Add the Error Trigger**
- Click `+` in the canvas
- Search: `Error Trigger` → click it
- This node fires automatically whenever a workflow it's linked to fails

**Step 3: Add a Telegram node**
- Connect a Telegram node to the Error Trigger
- Use the same credential: `Telegram Bot - Daily Briefing`
- Same Chat ID as before
- Text (static, not expression): `⚠️ Daily Briefing failed! Check n8n execution log.`
- Parse Mode: HTML

**Step 4: Activate this error workflow**
- Toggle it to Active

**Step 5: Link it to your main workflow**
1. Go back to `Daily Market & Tech Briefing` workflow
2. Click the workflow Settings (gear icon or top menu)
3. Find **"Error Workflow"** setting
4. Select `Error Handler` from the dropdown
5. Save

### ✅ CHECKLIST — Step 4.3
- [ ] `Error Handler` workflow created
- [ ] Error Trigger node added
- [ ] Telegram node added with alert text
- [ ] `Error Handler` workflow is Active
- [ ] Main workflow's Error Workflow setting points to `Error Handler`

---

## Step 4.4 — Ultimate Verification (Next Morning)

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step matters
Everything you've done so far — all the testing, all the configurations — has been verified by you manually triggering the workflow. The final proof that the project is truly complete is when n8n fires the trigger automatically, without any action from you, at 8:00 AM the next morning.

### WHAT TO DO
Nothing. Simply:
1. Make sure n8n is running (or you're on Cloud)
2. Leave everything as-is
3. Go to sleep
4. At 8:05 AM the next morning, check your Telegram

### WHAT SUCCESS LOOKS LIKE
- Your Telegram shows the daily briefing message at approximately 8:00 AM
- You did not trigger it manually
- In n8n's execution log, the most recent entry shows a timestamp of ~8:00 AM and a "Success" status
- The execution type shows "Schedule" (not "Manual")

### IF IT DIDN'T WORK
Check in this order:
1. **Is n8n running?** Run `pm2 list` in terminal. If n8n is not "online", restart it.
2. **Is the workflow Active?** Open n8n and check the toggle.
3. **What does the execution log say?** Look for a failed run around 8 AM.
4. **Share the error with AI** — with the execution log error, AI can diagnose exactly what happened.

### ✅ FINAL CHECKLIST — Step 4.4
- [ ] n8n is confirmed running overnight (PM2 or Cloud)
- [ ] Workflow is Active (green toggle)
- [ ] ⭐ Automated briefing received on Telegram at 8:00 AM
- [ ] Execution log shows a "Schedule" type run at ~8:00 AM with Success status
- [ ] You did not manually trigger it

---

# 🎉 Project Complete

If you've received the automated morning briefing, you have successfully:

1. Built a production-quality 5-node n8n workflow from scratch
2. Integrated two real-world REST APIs without any API keys
3. Written n8n expressions to transform and format live data
4. Configured Telegram bot delivery with HTML formatting
5. Set up automated scheduling with a cron trigger
6. Deployed a monitored, always-running automation

**The pattern you've mastered:**
```
Trigger → Fetch → Map → Deliver
```
This is the foundation of every automation in this 12-project roadmap.

---

*n8n Project 1 of 12 | Phase 1 — Canvas and Data Mastery*
*Cost: ₹0 | Time: 2-4 hours*
