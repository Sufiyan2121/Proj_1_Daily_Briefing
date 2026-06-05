# Product Design Document (PDD): Daily Market & Tech Briefing

**Version:** 1.1  
**Status:** Draft/Expanded  
**Last Updated:** 2026-04-21  
**Owner:** Project Lead  

---

## 1. Executive Summary

The **Daily Market & Tech Briefing** is a sophisticated, fully automated notification system engineered to deliver high-signal, low-noise information to a user's Telegram account every morning. In an era of information overload, this system serves as a "curated dashboard" delivered as a single push notification, eliminating the friction of opening multiple applications to check the weather and financial markets.

The system leverages **n8n**, a powerful low-code workflow automation tool, to orchestrate data retrieval from external APIs and format that data into a human-centric summary. By combining real-time weather data with cryptocurrency market trends, the briefing provides the user with the essential context needed to start their day efficiently.

---

## 2. Project Vision & Goals

### 2.1 The Problem Statement
Users often waste the first 10-15 minutes of their day toggling between weather apps and finance trackers. This fragmented experience leads to "app fatigue" and unnecessary distractions. There is a need for a consolidated, "push-based" delivery system that provides just the essential metrics without requiring user initiation.

### 2.2 Primary Objectives
- **Zero-Touch Automation**: Once deployed, the system must operate independently without any manual triggers or maintenance for standard operations.
- **Information Density**: Maximize the value-to-word ratio. The briefing should be scannable in under 10 seconds.
- **Cost Efficiency**: Maintain a $0/month operational cost by utilizing free-tier APIs and self-hosted infrastructure.
- **Extensibility**: The architecture must be modular, allowing the addition of new data sources (e.g., stock prices, calendar events, AI-generated news summaries) with minimal reconfiguration.

---

## 3. Target Audience & Personas

### 3.1 The "Efficient Professional"
- **Goal**: Wants a quick snapshot of the day's environmental and financial conditions before starting work.
- **Pain Point**: Hates redundant app navigation.
- **Value**: Values timeliness and clarity over exhaustive detail.

### 3.2 The "Automation Enthusiast"
- **Goal**: Wants to see a working example of n8n integration with various REST APIs.
- **Pain Point**: Difficulty finding clean, modular templates for daily briefings.
- **Value**: Values the technical implementation and the ability to fork/modify the workflow.

---

## 4. Detailed Functional Requirements

| ID | Requirement | Detailed Description | Priority |
|----|-------------|----------------------|----------|
| **FR1** | **Scheduled Trigger** | The system must use a Cron-based trigger to initiate the workflow precisely at a user-defined time (default: 08:00 AM) every day. | P0 |
| **FR2** | **Weather Retrieval** | Integration with `wttr.in` to fetch current temperature, perceived temperature, weather conditions (e.g., Sunny, Rainy), and wind speed for a specific city. | P0 |
| **FR3** | **Crypto Retrieval** | Integration with `CoinGecko` API to fetch the current USD price of Bitcoin (BTC) and its 24-hour percentage change. | P0 |
| **FR4** | **Data Normalization** | Raw JSON outputs from diverse APIs must be parsed and normalized into a consistent internal data structure before formatting. | P0 |
| **FR5** | **Message Templating** | The system must inject normalized data into a pre-defined HTML/Markdown template to ensure consistent visual delivery. | P0 |
| **FR6** | **Telegram Delivery** | The finalized string must be dispatched via the Telegram Bot API using a specific `bot_token` and `chat_id`. | P0 |
| **FR7** | **Visual Enhancement** | Use of emojis (e.g., ☀️, 📉, 🚀) and bold formatting to highlight key metrics and improve scannability. | P1 |
| **FR8** | **Dynamic Dating** | The briefing must include the current date formatted in a human-readable way (e.g., "Tuesday, April 21st"). | P1 |
| **FR9** | **Error Notifications** | If a critical API fails, the system should attempt a retry or send a "Partial Briefing" notification rather than failing silently. | P2 |

---

## 5. Non-Functional Requirements

### 5.1 Reliability & Availability
- **Uptime**: The system should maintain 99% reliability for morning deliveries.
- **Resilience**: The workflow must implement timeouts for HTTP requests to prevent the n8n instance from hanging on a slow API response.
- **Graceful Degradation**: If the Crypto API is down but Weather is up, the system should still deliver the weather portion of the briefing.

### 5.2 Performance
- **Execution Latency**: The total time from the Cron trigger to the Telegram message arrival should be $< 15$ seconds.
- **Resource Footprint**: The workflow must be optimized to run on low-resource environments (e.g., a Raspberry Pi or a small VPS).

### 5.3 Maintainability & Scalability
- **Modular Nodes**: Each data source must be handled by a separate branch or node group to allow for easy swapping of providers (e.g., moving from `wttr.in` to OpenWeatherMap).
- **Configurability**: City names, Currency preferences, and Bot tokens should be stored as n8n environment variables or in a "Configuration" node.

### 5.4 Security
- **Credential Management**: API tokens and Bot tokens must be stored using n8n's encrypted credentials store, never hardcoded in the workflow JSON.

---

## 6. System Architecture

### 6.1 High-Level Logic Flow
`Trigger (Cron)` $\rightarrow$ `Parallel Data Fetching (Weather & Crypto)` $\rightarrow$ `Data Transformation (JS/Expression)` $\rightarrow$ `Template Rendering` $\rightarrow$ `Telegram Dispatch`.

### 6.2 Component Breakdown

#### A. The Orchestrator (n8n)
Acts as the central nervous system. It manages the timing, handles the HTTP requests, transforms the data, and manages the logic flow.

#### B. Data Providers (APIs)
- **Weather**: `wttr.in` provides a lightweight, no-auth-required JSON interface for weather data.
- **Markets**: `CoinGecko` provides a robust, free-tier API for cryptocurrency market data.

#### C. Delivery Channel (Telegram)
The Telegram Bot API allows for programmatic message sending. The bot acts as the interface between the n8n server and the user's mobile device.

### 6.3 Sequence Diagram (Textual)
1. **n8n Scheduler** $\rightarrow$ Fires at 08:00.
2. **n8n** $\rightarrow$ Request `GET /?format=j1` from `wttr.in`.
3. **wttr.in** $\rightarrow$ Returns Weather JSON.
4. **n8n** $\rightarrow$ Request `GET /simple/price` from `CoinGecko`.
5. **CoinGecko** $\rightarrow$ Returns Price JSON.
6. **n8n Transformation Node** $\rightarrow$ Combines data $\rightarrow$ Applies Formatting.
7. **n8n** $\rightarrow$ Request `POST /sendMessage` to Telegram API.
8. **Telegram** $\rightarrow$ Pushes notification to User.

---

## 7. Technical Specifications

### 7.1 Weather Integration (`wttr.in`)
- **Endpoint**: `https://wttr.in/[city]?format=j1`
- **Method**: `GET`
- **Key Fields to Extract**:
  - `current_condition[0].temp_C`: Current Temperature in Celsius.
  - `current_condition[0].weatherDesc[0].value`: Brief weather description.
  - `current_condition[0].feelslike_C`: Perceived temperature.
  - `current_condition[0].windspeedKmph`: Wind speed.

### 7.2 Market Integration (`CoinGecko`)
- **Endpoint**: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true`
- **Method**: `GET`
- **Key Fields to Extract**:
  - `bitcoin.usd`: Current price in USD.
  - `bitcoin.usd_24h_change`: Percentage change over last 24 hours.

### 7.3 Telegram Integration
- **Method**: `sendMessage`
- **Payload**:
  - `chat_id`: User's unique Telegram Chat ID.
  - `text`: The final formatted briefing string.
  - `parse_mode`: `HTML` (to support `<b>`, `<i>`, etc.).

---

## 8. n8n Workflow Design

### 8.1 Node Configuration Detail

#### Node 1: Schedule Trigger
- **Interval**: Daily.
- **Time**: 08:00.
- **Timezone**: User's local timezone.

#### Node 2: HTTP Request (Weather)
- **URL**: `https://wttr.in/London?format=j1` (City configurable).
- **Response Format**: JSON.
- **Error Handling**: On Fail $\rightarrow$ Continue (to allow partial briefing).

#### Node 3: HTTP Request (Crypto)
- **URL**: `https://api.coingecko.com/api/v3/simple/price?ids=bitcoin&vs_currencies=usd&include_24hr_change=true`.
- **Response Format**: JSON.
- **Error Handling**: On Fail $\rightarrow$ Continue.

#### Node 4: Set/Code Node (Transformation)
This node uses a JavaScript expression to clean and format the data:
```javascript
const weather = $node["Weather API"].json.current_condition[0];
const crypto = $node["Crypto API"].json.bitcoin;

return {
  date: new Date().toLocaleDateString('en-US', { weekday: 'long', month: 'long', day: 'numeric' }),
  temp: weather.temp_C,
  desc: weather.weatherDesc[0].value,
  btc_price: crypto.usd,
  btc_change: crypto.usd_24h_change.toFixed(2)
};
```

#### Node 5: Telegram Node
- **Resource**: Message.
- **Operation**: Send.
- **Text**: (See Section 9 for template).

---

## 9. User Experience & Message Design

### 9.1 Message Template
The final output is designed to be visually balanced.

**Template Structure:**
`<b>☀️ GOOD MORNING, [USER]!</b>`
`📅 <i>[Current Date]</i>`
`--------------------------------`
`<b>🌡️ WEATHER</b>`
`Condition: [Description]`
`Temp: [Temp]°C (Feels like [FeelsLike]°C)`
`Wind: [Wind] km/h`
`--------------------------------`
`<b>💰 MARKET UPDATE</b>`
`Bitcoin: $[Price]`
`24h Change: [Change]% [Emoji]`
`--------------------------------`
`🚀 <i>Have a productive day!</i>`

### 9.2 Conditional Logic for Emojis
- If `btc_change` $> 0 \rightarrow$ use 🟢 or 🚀.
- If `btc_change` $< 0 \rightarrow$ use 🔴 or 📉.

---

## 10. Error Handling & Reliability Strategy

### 10.1 API Failure Modes
| Failure Scenario | System Response | User Experience |
|------------------|-----------------|-------------------|
| Weather API Down | Skip weather block | Briefing arrives with only Crypto data. |
| Crypto API Down  | Skip crypto block | Briefing arrives with only Weather data. |
| Telegram API Down| Retry 3x (exp backoff)| No message delivered; logs error in n8n. |
| n8n Server Down  | N/A | No message delivered. |

### 10.2 Monitoring
- **Execution Logs**: n8n's internal execution history will be monitored for `Failed` status.
- **Health Check**: An optional separate workflow could be created to ping the n8n instance and notify the user if the system is offline.

---

## 11. Implementation Roadmap

### Phase 1: Foundation (MVP)
- [ ] Setup n8n instance (Self-hosted/Cloud).
- [ ] Configure Telegram Bot via BotFather.
- [ ] Implement basic Cron $\rightarrow$ Weather $\rightarrow$ Telegram flow.
- [ ] Implement basic Cron $\rightarrow$ Crypto $\rightarrow$ Telegram flow.

### Phase 2: Refinement & Polishing
- [ ] Create a single consolidated transformation node.
- [ ] Apply HTML formatting and Emojis to the Telegram message.
- [ ] Implement dynamic date formatting.
- [ ] Test across different timezones.

### Phase 3: Robustness & Scaling
- [ ] Add error handling (Continue on Fail).
- [ ] Parameterize city and coin IDs for easy updates.
- [ ] Implement "Partial Briefing" logic.
- [ ] Conduct 7-day reliability test.

---

## 12. Testing & Validation Plan

### 12.1 Unit Testing
- **Data Mapping**: Verify that the JS transformation node correctly handles `null` or `undefined` values from APIs without crashing.
- **Formatting**: Test the HTML string output against the Telegram Bot API's parser to ensure no tags are broken.

### 12.2 Integration Testing
- **API Connectivity**: Trigger the HTTP nodes manually to verify response times and JSON structure consistency.
- **End-to-End (E2E)**: Schedule the trigger for 1 minute in the future and verify the push notification arrives on the mobile device.

### 12.3 User Acceptance Testing (UAT)
- **Readability Check**: Verify the message is fully visible on a standard smartphone screen without excessive scrolling.
- **Timing Check**: Ensure the message arrives exactly at 08:00 AM.

---

## 13. Future Extensions (Wishlist)

### 13.1 Data Source Expansion
- **Ethereum/Solana**: Add top 5 cryptocurrencies to the market section.
- **Stock Market**: Integrate with Yahoo Finance or Alpha Vantage for S&P 500 updates.
- **AI News Summary**: Use an LLM (e.g., GPT-4 or Claude) to scrape top 3 tech headlines and summarize them in one sentence each.
- **Calendar Integration**: Fetch the first 3 events from Google Calendar for the day.

### 13.2 UX Enhancements
- **Interactive Buttons**: Add Telegram "Inline Buttons" (e.g., "View More", "Refresh") to trigger on-demand updates.
- **Customizable Schedule**: Allow the user to change the briefing time via a Telegram command (`/settime 09:00`).

---

## 14. Appendix & References

- **n8n Documentation**: [https://docs.n8n.io](https://docs.n8n.io)
- **CoinGecko API Docs**: [https://www.coingecko.com/en/api](https://www.coingecko.com/en/api)
- **wttr.in Documentation**: [https://wttr.in/:help](https://wttr.in/:help)
- **Telegram Bot API**: [https://core.telegram.org/bots/api](https://core.telegram.org/bots/api)
