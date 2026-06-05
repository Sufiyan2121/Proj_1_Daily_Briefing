# Architecture Document: Daily Market & Tech Briefing

## 1. System Architecture
The system follows a **Linear Pipeline Architecture** based on the `Trigger → Fetch → Map → Deliver` pattern. It is a stateless, event-driven workflow orchestrated by n8n.

### High-Level Architecture Diagram
```mermaid
graph LR
    A[Schedule Trigger] --> B[Fetch Weather]
    B --> C[Fetch Bitcoin Price]
    C --> D[Format Message]
    D --> E[Send Briefing]
    
    subgraph "External APIs"
        B --- API1(wttr.in)
        C --- API2(CoinGecko)
    end
    
    subgraph "Notification Layer"
        E --- TG(Telegram Bot API)
    end
```

## 2. Component Breakdown

### 2.1 Trigger Layer
- **Node**: `Schedule Trigger`
- **Configuration**: Cron expression `0 8 * * *`
- **Responsibility**: Initiates the workflow daily at 8:00 AM local time.

### 2.2 Data Acquisition Layer (Fetch)
The system uses the `HTTP Request` node to interact with REST APIs using `GET` methods.

| Source | API Endpoint | Data Extracted | Auth |
|--------|--------------|----------------|------|
| **Weather** | `https://wttr.in/{city}?format=j1` | Temperature, Humidity, Wind, Condition | None |
| **Crypto** | `https://api.coingecko.com/api/v3/simple/price` | Current BTC Price (USD), 24h Change | None |

### 2.3 Transformation Layer (Map)
- **Node**: `Set Node`
- **Operation**: Data Mapping & String Interpolation.
- **Logic**: 
    - Extracts nested JSON fields from previous nodes using n8n expressions (e.g., `{{ $('Fetch Weather').item.json... }}`).
    - Applies JavaScript methods for formatting:
        - `.toLocaleString()` for currency thousands separators.
        - `.toFixed(2)` for percentage precision.
        - Ternary operators for conditional emojis (📈/📉).
    - Wraps the final string in HTML tags (`<b>`) for Telegram's HTML parse mode.

### 2.4 Delivery Layer (Deliver)
- **Node**: `Telegram Node`
- **Integration**: Telegram Bot API.
- **Configuration**: 
    - **Parse Mode**: `HTML`
    - **Chat ID**: Static User ID.
    - **Credential**: Bot API Token.

## 3. Data Flow Analysis
1. **Input**: Time-based event (Cron).
2. **Intermediate State 1**: Raw JSON from `wttr.in` (Weather Data).
3. **Intermediate State 2**: Raw JSON from `CoinGecko` (Market Data).
4. **Intermediate State 3**: A single string object `{ "message": "..." }` created by the Set node.
5. **Output**: HTTPS POST request to Telegram API $\rightarrow$ Push Notification.

## 4. Technical Constraints & Considerations
- **Rate Limiting**: Using CoinGecko's free tier, the system is limited to 10-15 calls/min. Since the workflow runs once daily, this is well within limits.
- **Error Handling**: In the current basic architecture, a failure in any "Fetch" node will stop the execution. (Future improvement: Add Error Trigger workflows).
- **Dependency**: The system relies on the n8n instance being active at the scheduled time (especially for self-hosted local installs).

## 5. Deployment Model
- **Execution Environment**: n8n (Self-hosted via npm/Docker or n8n Cloud).
- **Connectivity**: Outbound HTTPS (Port 443) required for API calls.
- **Persistence**: No database used; the system is purely transactional.
