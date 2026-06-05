# 📘 Detailed Guide — Phase 1: Build the Core Workflow

> In this phase you build all 5 nodes of the workflow, one at a time.
> The rule is: add a node → configure it → TEST IT → only then add the next one.
> Never skip the test step. A problem caught at node 2 takes 30 seconds to fix. The same problem found at node 5 takes 20 minutes to trace back.

---

## Step 1.1 — Create & Name the Workflow

### 🧑‍💻 WHO DOES THIS: You (Human Developer)

### WHY this step exists
n8n organises your work into "workflows" — each workflow is a separate automation. Naming it immediately prevents accidental loss (n8n may auto-save drafts with generic names) and makes it easy to find later when you have multiple projects.

### WHAT you'll see on the n8n dashboard
The dashboard shows a list of your workflows (empty at first). In the top-right corner there is a blue **"+ New workflow"** or **"Add workflow"** button.

### HOW to do it
1. Click **+ New workflow**
2. You land on a blank canvas — a dark grey grid background with a **+** icon in the center
3. At the very top of the screen, there is a text field showing **"My workflow"** — this is the name
4. Click on it. It becomes an editable text input.
5. Clear the text and type: `Daily Market & Tech Briefing`
6. Press **Enter** to confirm
7. Immediately press `Cmd+S` (Mac) or `Ctrl+S` (Windows) to save

### WHAT IT LOOKS LIKE when done correctly
- Top bar shows: `Daily Market & Tech Briefing`
- The canvas is empty (just the grid and the central + button)
- No "unsaved changes" indicator in the top bar

### ✅ CHECKLIST — Step 1.1
- [ ] New workflow created from dashboard
- [ ] Name set to `Daily Market & Tech Briefing`
- [ ] Saved (Cmd+S / Ctrl+S)

---

## Step 1.2 — Add the Schedule Trigger Node

### 🤝 WHO DOES THIS: Both (You add the node in UI, AI provides config values)

### WHY this step exists
Every n8n workflow must start with a trigger — something that causes the workflow to begin. Without a trigger, the workflow sits dormant forever. The **Schedule Trigger** is a time-based trigger: it tells n8n "start this workflow at this exact time every day." It is equivalent to a cron job in Linux but configured visually.

### WHAT the Schedule Trigger does technically
n8n runs an internal scheduler. When you configure a Schedule Trigger with a cron expression, n8n registers that expression. At the specified time, n8n's internal clock fires the trigger, which then passes an empty data object to the next node. The rest of the workflow executes from there.

### WHY we use Cron Expression instead of the simpler "Days" option
n8n offers a dropdown with options like "Minutes", "Hours", "Days". These are simpler to understand but less precise. "Cron Expression" is the industry standard and gives exact minute-level control. The expression `0 8 * * *` means "at exactly minute 0 of hour 8, every day, every month, every day of the week." Using the simpler "Days" option at 08:00 also works, but learning cron now prepares you for every other scheduling task you'll ever do.

### HOW to add the node
1. Click the **+** button in the center of the empty canvas
2. A panel slides in from the right — this is the **node picker**
3. There's a search box at the top of this panel. Type: `Schedule`
4. You'll see **"Schedule Trigger"** in the results — click it
5. The node appears on the canvas as a rectangle and the settings panel opens on the right

### HOW to configure it

**In the right-side settings panel:**

**Field: "Trigger Interval"**
- By default it shows a dropdown set to something like "Days" or "Hours"
- Click the dropdown → select **"Cron Expression"**
- A new text input field appears below it labeled "Cron Expression"

**Field: "Cron Expression"**
- Click the input field
- Type exactly: `0 8 * * *`
- Do not add any quotes or extra spaces

**Understanding what `0 8 * * *` means:**
```
Field:    Minute  Hour  Day-of-Month  Month  Day-of-Week
Value:       0     8         *          *         *
Meaning:    :00   8AM    every day  every month  every day
```
Translation: "At 8:00 AM, every day, regardless of month or weekday."

**Field: "Timezone"**
- Scroll down in the settings panel
- Find the **Timezone** dropdown
- This is important. n8n defaults to UTC. If you leave it as UTC, the workflow fires at 8 AM UTC — which is 1:30 PM in India (IST is UTC+5:30). You'd receive your "morning" briefing in the afternoon.
- Click the dropdown and search for your timezone:
  - India: `Asia/Kolkata`
  - UK: `Europe/London`
  - US East: `America/New_York`
  - US West: `America/Los_Angeles`

**Rename the node:**
- At the very top of the settings panel, there's a field with the node's name showing "Schedule Trigger"
- Click it → clear → type: `Daily 8AM Trigger`
- Press Enter

**Save:**
- Press `Cmd+S` / `Ctrl+S`

### WHAT IT LOOKS LIKE when done correctly
- On the canvas: a rectangle node with a clock icon, labeled `Daily 8AM Trigger`
- In the settings panel: cron expression shows `0 8 * * *`, timezone shows your local TZ
- The node has one output connection point (a small arrow) on its right side

### WHAT WRONG LOOKS LIKE
- Timezone left as UTC → workflow fires at wrong time (1:30 PM in India instead of 8 AM)
- Cron entered with quotes like `"0 8 * * *"` → n8n will reject it or behave unexpectedly
- Node not renamed → later, expression references will use wrong name

### ✅ CHECKLIST — Step 1.2
- [ ] Schedule Trigger node added to canvas
- [ ] Trigger Interval set to "Cron Expression" (not Days/Hours)
- [ ] Cron value is exactly `0 8 * * *`
- [ ] Timezone set to your local timezone (not UTC)
- [ ] Node renamed to `Daily 8AM Trigger`
- [ ] Saved

---

## Step 1.3 — Add the Weather HTTP Request Node

### 🤝 WHO DOES THIS: Both (You add/configure the node, AI provides the URL)

### WHY this step exists
We need live weather data. The HTTP Request node in n8n can call any URL on the internet and return the response. Think of it as n8n's version of pasting a URL in your browser — except it saves the response as structured data you can use in later nodes.

### WHAT the HTTP Request node does
It sends an HTTP request (a GET request in this case — just fetching data, not sending any) to the URL you specify, waits for the response, and outputs the response body as JSON data. Every subsequent node in the workflow can then access that JSON.

### HOW to add the node
1. Hover your mouse over the **right side** of the `Daily 8AM Trigger` node
2. A grey **+** arrow appears on the right edge of the node — click it
3. The node picker opens again — search: `HTTP Request`
4. Click **"HTTP Request"** — the node appears on the canvas, already connected to the trigger via a line

### HOW to configure it

**Field: "Method"**
- This is already set to `GET` by default — leave it
- GET means "retrieve data from this URL" — we are not sending any data, just fetching

**Field: "URL"**
- Click the URL input field
- Paste exactly:
  ```
  https://wttr.in/Goa?format=j1
  ```
- Replace `Goa` with your city name. If your city has a space, use `+`: `New+Delhi`, `Kuala+Lumpur`
- The `?format=j1` is a **query parameter** that tells wttr.in to return JSON instead of its default HTML weather graphic. This is not optional.

**Field: "Authentication"**
- Leave as `None` — wttr.in is a free public API that requires no authentication

**Everything else:**
- Leave all other fields (Headers, Query Parameters, Body, etc.) at their defaults

**Rename:**
- Click the node name at top of settings → type: `Fetch Weather` → Enter

### TEST THIS NODE NOW
This is the most important habit to build. Do not move on until this node is tested.

1. With the `Fetch Weather` node selected (settings panel open), look at the bottom of the settings panel
2. Find the **"Test step"** button — click it
3. Alternatively press `Cmd+Enter` / `Ctrl+Enter`

**What happens:**
- n8n sends the GET request to wttr.in right now, in real time
- The node border changes color:
  - **Green** = success (data received)
  - **Red** = error (something went wrong)
- Below the canvas, an **Output panel** slides up showing the response data

### READING THE OUTPUT
When the node turns green, click on it. The bottom panel shows:
- **Table** tab: a spreadsheet view of the top-level fields
- **JSON** tab: the raw JSON response — click this tab
- **Schema** tab: the shape/structure of the data

Click **JSON**. You'll see a large nested object. Scroll through it. You should see these top-level keys:
- `current_condition` — an array with one object containing current weather
- `nearest_area` — an array identifying the location
- `weather` — an array of 3 items (today + 2-day forecast)

### WHAT WRONG LOOKS LIKE
- **Node turns red with "Error"** — usually means the URL is wrong. Check for typos.
- **Node turns green but output looks like HTML** — you forgot `?format=j1`
- **`nearest_area` shows a different city** — wttr.in detected the nearest known city. This is okay. The data is still for your location.

### ✅ CHECKLIST — Step 1.3
- [ ] HTTP Request node added, connected to `Daily 8AM Trigger`
- [ ] Method is GET
- [ ] URL is `https://wttr.in/[YourCity]?format=j1` with your actual city
- [ ] Authentication is None
- [ ] Node renamed to `Fetch Weather`
- [ ] Test step clicked — node is GREEN
- [ ] Output panel shows JSON with `current_condition` array

---

## Step 1.4 — Explore Weather JSON & Pin Test Data

### 🤝 WHO DOES THIS: Both (AI provides field map, You verify and pin)

### WHY this step exists
The JSON response from wttr.in contains dozens of fields. In the next steps you'll write expressions that pull specific values from this JSON. If you don't know the exact path to each field, your expressions will produce `undefined`. This step is about mapping the exact location of every piece of data you need before you write a single expression.

### WHAT "pinning data" means
When you test a node, n8n stores the output temporarily in memory. But if you refresh the page or come back later, that data is gone — and to get it back you'd need to run the API call again. "Pinning" saves that test output permanently within the workflow file. Pinned data is used by downstream nodes when you test them, which means you don't need to re-call the API every time. This also prevents you from hitting rate limits during development.

### HOW to read the JSON structure

In the output panel's JSON tab, the structure looks like this (simplified):
```json
{
  "current_condition": [
    {
      "temp_C": "31",
      "humidity": "74",
      "windspeedKmph": "18",
      "FeelsLikeC": "36",
      "weatherDesc": [
        { "value": "Partly Cloudy" }
      ]
    }
  ],
  "nearest_area": [
    {
      "areaName": [
        { "value": "Goa" }
      ]
    }
  ],
  "weather": [
    { "maxtempC": "34", "mintempC": "26" },
    { "maxtempC": "33", "mintempC": "25" },
    { "maxtempC": "32", "mintempC": "24" }
  ]
}
```

**Reading the paths:**
- `current_condition` is an **array** (shown by `[...]`)
- `[0]` means "take the first item in the array" (arrays are zero-indexed in programming)
- `.temp_C` means "get the field named temp_C from that item"

So `current_condition[0].temp_C` = `"31"` (the temperature as a string)

**In n8n expressions, you write it as:**
```
{{ $json.current_condition[0].temp_C }}
```

The `$json` refers to the current node's JSON output.

**All fields you'll need:**
```
$json.current_condition[0].temp_C              → Temperature
$json.current_condition[0].humidity            → Humidity %
$json.current_condition[0].windspeedKmph       → Wind speed
$json.current_condition[0].FeelsLikeC          → Feels Like temp
$json.current_condition[0].weatherDesc[0].value → Sky description
$json.nearest_area[0].areaName[0].value        → City name
```

Notice that `weatherDesc` is also an array — so it needs `[0].value` as well.

### HOW to pin the data
1. In the output panel, look for a **pin icon** (📌) — usually in the top-right corner of the output panel
2. Click it
3. The node on the canvas now shows a small pin icon on it
4. The pinned data will be used by all downstream nodes when you test them

### ✅ CHECKLIST — Step 1.4
- [ ] JSON tab opened in output panel
- [ ] `current_condition[0].temp_C` located — shows a temperature number
- [ ] `current_condition[0].weatherDesc[0].value` located — shows weather description text
- [ ] `nearest_area[0].areaName[0].value` located — shows your city
- [ ] Pin icon clicked — node shows pin indicator
- [ ] You understand why `[0]` is needed for arrays

---

## Step 1.5 — Add the Bitcoin HTTP Request Node

### 🤝 WHO DOES THIS: Both (You add/configure, AI provides URL)

### WHY this step exists
We need the second piece of data — Bitcoin price — from a different source. This is a separate HTTP Request node chained after the weather node. In n8n, you can have as many HTTP Request nodes as you need, each calling a different API.

### IMPORTANT: How data flows here
The `Fetch Bitcoin Price` node receives the **weather data** as its input (because it's connected after `Fetch Weather`). That's fine — the HTTP Request node ignores its input and just calls its configured URL. But this means the weather data is no longer the "current" `$json` — you'll need to reference it by node name when you use it later. (AI handles this in the expression template at Step 1.6.)

### HOW to add the node
1. Hover over right side of `Fetch Weather` → click the **+** arrow
2. Search `HTTP Request` → click it
3. The new node appears connected to `Fetch Weather`

### HOW to configure it

**Method:** `GET` (default — leave it)

**URL:** Paste exactly:
```
https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true
```

Breaking down what this URL requests:
- `ids=bitcoin` → we want Bitcoin's data
- `vs_currencies=usd` → price in US dollars
- `include_24hr_change=true` → also return the 24-hour percentage change

**Authentication:** None (CoinGecko free tier needs no key)

**Rename:** `Fetch Bitcoin Price`

### TEST and PIN
1. Click **Test step**
2. Node should turn green
3. Output shows:
   ```json
   {
     "bitcoin": {
       "usd": 67432,
       "usd_24h_change": 2.3147
     }
   }
   ```
4. Click the pin icon (📌) to pin this data

**Fields you'll use:**
```
$json.bitcoin.usd             → Current price (e.g., 67432)
$json.bitcoin.usd_24h_change  → 24h % change (e.g., 2.3147)
```

### WHAT WRONG LOOKS LIKE
- `429` error → You've hit CoinGecko's rate limit (10-15 requests/minute free). Wait 60 seconds and test again.
- `{}` empty object → CoinGecko returned no data. The URL might be malformed. Re-paste it carefully.
- Test step freezes → Network issue. Check internet connection.

### ✅ CHECKLIST — Step 1.5
- [ ] HTTP Request node added, connected to `Fetch Weather`
- [ ] URL pasted exactly (copy character by character)
- [ ] Node renamed to `Fetch Bitcoin Price`
- [ ] Test step clicked — node is GREEN
- [ ] Output shows `bitcoin.usd` (a number) and `bitcoin.usd_24h_change` (a decimal)
- [ ] Test data pinned

---

## Step 1.6 — Add the Set Node to Format the Message

### 🤝 WHO DOES THIS: Both (You configure the node structure, AI writes the full template)

### WHY this step exists
This is the **Map** step in the Trigger→Fetch→Map→Deliver pattern. You now have two separate JSON responses: weather data (from 2 nodes back) and crypto data (from the previous node). The Set node's job is to combine them into a single, clean, HTML-formatted string that Telegram can display as a beautiful message.

### WHAT the Set node does
The Set node creates a completely new data object. Instead of passing through all the raw API data, it lets you define exactly which fields to create. You turn on "Keep Only Set" to discard all incoming data and output only what you define. You're essentially writing: "Create a new field called `message` whose value is this template string."

### HOW to add and configure the node structure

**Add the node:**
1. Hover over right side of `Fetch Bitcoin Price` → click **+**
2. Search `Set` → click it
3. Rename to: `Format Message`

**Configure the structure:**
1. Find the **"Keep Only Set"** toggle in the settings panel → turn it **ON**
   - This means only the fields you define below will be output
   - Without this, ALL the messy API data from previous nodes floods through
2. Click **"Add Value"**
3. From the dropdown that appears, select **"String"**
4. A row appears with two fields: **Name** and **Value**
5. In **Name**: type `message`
6. In **Value**: look for a small icon that indicates expression mode — it might look like `{}` or say "Expression". Click it to switch from static text to expression mode.

### HOW to enter the template (🤖 AI provides this)

Once you're in expression mode for the Value field, paste this entire template:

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

### UNDERSTANDING THE EXPRESSIONS

**Why `$('Fetch Weather').item.json` instead of just `$json`?**
At this point in the workflow, `$json` refers to the output of the immediately previous node (`Fetch Bitcoin Price`). To reach data from two nodes back, you reference it by name: `$('Fetch Weather').item.json`. This is one of n8n's most important features — you can access any node's data from anywhere in the workflow.

**The date expression:**
```javascript
{{ new Date().toLocaleDateString('en-IN', {weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'}) }}
```
This is plain JavaScript. `new Date()` creates the current date/time. `.toLocaleDateString('en-IN', {...})` formats it as "Sunday, 11 May 2026".

**The Bitcoin price with commas:**
```javascript
{{ Number($('Fetch Bitcoin Price').item.json.bitcoin.usd).toLocaleString() }}
```
`Number()` converts the value to a JavaScript number. `.toLocaleString()` formats it with commas: `67432` becomes `67,432`.

**The conditional emoji:**
```javascript
{{ $('Fetch Bitcoin Price').item.json.bitcoin.usd_24h_change > 0 ? '📈 +' : '📉 ' }}
```
This is a JavaScript ternary. If the 24h change is positive, show `📈 +`. Otherwise show `📉 `.

**HTML bold tags:**
```
<b>text</b>
```
Telegram supports basic HTML in messages when you set Parse Mode to HTML (done in the next step). The `<b>` tag makes text bold in the delivered message.

### TEST THIS NODE
1. Click **Test step**
2. Node turns green
3. Output shows one field: `message`
4. Click the value to expand it — you should see the full formatted text

### WHAT WRONG LOOKS LIKE
- **`undefined` in the output text** → A `$('Fetch Weather')` or `$('Fetch Bitcoin Price')` reference is failing. The most common cause: a typo in the node name. Check the spelling and spacing exactly.
- **Expression error on the date line** → Check that curly braces are correct: `{{ }}` not `{ }` or `{{}}`.
- **Template appears as one long line** → The expression mode field may have collapsed the newlines. This is a display issue only — the actual message will still have line breaks when sent to Telegram.

> 🤖 **If you see `undefined`:** Tell AI exactly which line shows undefined. AI will identify the exact broken path and provide the corrected expression.

### ✅ CHECKLIST — Step 1.6
- [ ] Set node added and connected to `Fetch Bitcoin Price`
- [ ] Node renamed to `Format Message`
- [ ] "Keep Only Set" toggle is ON
- [ ] One String field added, named `message`
- [ ] Value field switched to Expression mode
- [ ] Full template pasted (not just copied to clipboard — actually pasted into the field)
- [ ] Test step clicked — node is GREEN
- [ ] Output shows a single `message` field
- [ ] Expanded message contains no `undefined` or `null` values
- [ ] Date line shows today's date in readable format
- [ ] Temperature is a number (not blank)
- [ ] Bitcoin price shows with commas
- [ ] 24h change shows 📈 or 📉 with a decimal number

---

## Phase 1 Complete ✅

You now have a 4-node workflow that:
1. Would trigger every day at 8 AM
2. Fetches live weather data
3. Fetches live Bitcoin price
4. Combines them into a formatted message string

**Move to Phase 2 only when all checklists above are fully ticked.**
The next phase connects Telegram and delivers the actual message to your phone.
