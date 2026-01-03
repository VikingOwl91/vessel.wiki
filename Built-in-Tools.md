# Built-in Tools

Vessel includes five built-in tools that models can invoke automatically. These tools give models access to real-time information and computational capabilities.

## Overview

| Tool | Description |
|------|-------------|
| [[#web_search]] | Search the internet for current information |
| [[#fetch_url]] | Read content from any webpage |
| [[#calculate]] | Evaluate mathematical expressions |
| [[#get_location]] | Detect user's geographic location |
| [[#get_current_time]] | Get current date and time |

## web_search

Search the internet using DuckDuckGo. Returns relevant results with titles, snippets, and URLs.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `query` | string | Yes | Search query |
| `numResults` | integer | No | Number of results (default: 5, max: 10) |
| `site` | string | No | Limit to specific site (e.g., "reddit.com") |
| `freshness` | string | No | Time filter: "day", "week", "month", "year" |
| `region` | string | No | Region code (e.g., "us-en", "uk-en") |

### Response

```json
{
  "results": [
    {
      "title": "Page Title",
      "snippet": "Brief description of the page content...",
      "url": "https://example.com/page"
    }
  ],
  "query": "original search query"
}
```

### Example Usage

When a user asks:
> "What's the latest news about AI?"

The model might call:
```json
{
  "name": "web_search",
  "arguments": {
    "query": "latest AI news",
    "numResults": 5,
    "freshness": "week"
  }
}
```

### Notes

- Results are fetched via the backend to avoid CORS issues
- DuckDuckGo is used for privacy (no tracking)
- Rate limiting may apply during heavy usage

---

## fetch_url

Fetch and extract content from any webpage. Returns cleaned text content, not raw HTML.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `url` | string | Yes | URL to fetch |
| `maxLength` | integer | No | Max characters to return (default: 50000) |
| `timeout` | integer | No | Timeout in seconds (default: 30, max: 60) |

### Response

```json
{
  "url": "https://example.com/article",
  "title": "Article Title",
  "content": "The extracted text content of the page...",
  "contentLength": 12345,
  "truncated": false
}
```

### Example Usage

When a user asks:
> "Summarize this article: https://example.com/article"

The model might call:
```json
{
  "name": "fetch_url",
  "arguments": {
    "url": "https://example.com/article",
    "maxLength": 10000
  }
}
```

### Content Extraction

The backend uses multiple strategies:

1. **curl/wget** - Fast, handles most sites
2. **Headless browser** - For JavaScript-rendered content
3. **Readability** - Extracts main content, removes navigation/ads

### Notes

- Large pages are truncated to `maxLength`
- JavaScript-heavy sites may require the headless browser
- Some sites block automated access

---

## calculate

Safely evaluate mathematical expressions. Uses a custom recursive descent parser for security.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `expression` | string | Yes | Math expression to evaluate |

### Response

```json
{
  "expression": "sqrt(144) + 5^2",
  "result": 37,
  "formatted": "37"
}
```

### Supported Operations

**Basic Arithmetic:**
- Addition: `5 + 3`
- Subtraction: `10 - 4`
- Multiplication: `6 * 7`
- Division: `20 / 4`
- Exponentiation: `2^10` or `2**10`
- Modulo: `17 % 5`
- Parentheses: `(2 + 3) * 4`

**Functions:**

| Function | Description | Example |
|----------|-------------|---------|
| `sqrt(x)` | Square root | `sqrt(16)` → 4 |
| `abs(x)` | Absolute value | `abs(-5)` → 5 |
| `floor(x)` | Round down | `floor(3.7)` → 3 |
| `ceil(x)` | Round up | `ceil(3.2)` → 4 |
| `round(x)` | Round to nearest | `round(3.5)` → 4 |
| `log(x)` | Natural log | `log(e)` → 1 |
| `log10(x)` | Base-10 log | `log10(100)` → 2 |
| `exp(x)` | e^x | `exp(1)` → 2.718... |

**Trigonometry (radians):**

| Function | Description |
|----------|-------------|
| `sin(x)` | Sine |
| `cos(x)` | Cosine |
| `tan(x)` | Tangent |
| `asin(x)` | Arc sine |
| `acos(x)` | Arc cosine |
| `atan(x)` | Arc tangent |

**Hyperbolic:**

| Function | Description |
|----------|-------------|
| `sinh(x)` | Hyperbolic sine |
| `cosh(x)` | Hyperbolic cosine |
| `tanh(x)` | Hyperbolic tangent |

**Constants:**

| Constant | Value |
|----------|-------|
| `pi` | 3.14159... |
| `e` | 2.71828... |

### Example Expressions

```
2 + 2                    → 4
sqrt(144) + 5^2          → 37
sin(pi/2)                → 1
log10(1000)              → 3
(15 + 25) * 2 / 4        → 20
abs(-42) + ceil(3.14)    → 46
```

### Security

The calculator uses a safe recursive descent parser that only processes mathematical expressions. No arbitrary code can be executed.

### Notes

- Expression parsing is safe (dedicated math parser)
- Invalid expressions return an error message
- Very large numbers may lose precision

---

## get_location

Get the user's geographic location. Uses browser geolocation API with IP fallback.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `highAccuracy` | boolean | No | Request GPS accuracy (default: false) |

### Response

```json
{
  "latitude": 51.5074,
  "longitude": -0.1278,
  "accuracy": 50,
  "city": "London",
  "region": "England",
  "country": "United Kingdom",
  "countryCode": "GB",
  "source": "gps"
}
```

### Location Sources

| Source | Accuracy | Speed |
|--------|----------|-------|
| `gps` | High (meters) | Slow (seconds) |
| `ip` | Low (city-level) | Fast (instant) |

### Flow

1. **Browser geolocation** - Requests permission, uses GPS/WiFi
2. **IP fallback** - If browser fails, uses IP geolocation
3. **Backend lookup** - IP location resolved server-side

### Example Usage

When a user asks:
> "What's the weather like here?"

The model might call:
```json
{
  "name": "get_location",
  "arguments": {
    "highAccuracy": false
  }
}
```

Then use the result to search for local weather.

### Notes

- User must grant location permission for GPS
- IP location is less accurate but doesn't require permission
- Location is not stored or transmitted beyond the current request

---

## get_current_time

Get the current date and time with timezone support.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timezone` | string | No | IANA timezone (default: user's local) |
| `format` | string | No | Output format: "iso", "locale", "unix" |

### Response

```json
{
  "iso": "2024-01-15T14:30:00.000Z",
  "locale": "Monday, January 15, 2024 at 2:30:00 PM GMT",
  "unix": 1705329000000,
  "timezone": "Europe/London",
  "offset": "+00:00",
  "dayOfWeek": "Monday",
  "date": "2024-01-15",
  "time": "14:30:00"
}
```

### Timezone Examples

| Timezone | Location |
|----------|----------|
| `America/New_York` | US Eastern |
| `America/Los_Angeles` | US Pacific |
| `Europe/London` | UK |
| `Europe/Paris` | Central Europe |
| `Asia/Tokyo` | Japan |
| `Australia/Sydney` | Australia Eastern |

### Example Usage

When a user asks:
> "What time is it in Tokyo?"

The model might call:
```json
{
  "name": "get_current_time",
  "arguments": {
    "timezone": "Asia/Tokyo"
  }
}
```

### Notes

- Uses the browser's Intl API for timezone handling
- All IANA timezone identifiers are supported
- "locale" format adapts to user's language settings

---

## Enabling/Disabling Tools

All tools can be enabled or disabled from the **Tools** page:

- **Global toggle** - Enable/disable all tools at once
- **Per-tool toggle** - Enable/disable individual tools

Disabled tools are not sent to the model, so it won't try to use them.

## Tool Invocation

When tools are enabled, models receive tool definitions and can choose to invoke them. The flow is:

1. User sends a message
2. Model receives message + available tools
3. Model may respond with tool calls
4. Vessel executes the tools
5. Results are sent back to the model
6. Model generates final response

This happens automatically—you just see the conversation with tool results inline.

## Troubleshooting

### Tool Not Being Used

- Check that tools are enabled (global and per-tool)
- Make sure the model supports function calling
- Try prompting more explicitly (e.g., "search the web for...")

### Web Search Returns No Results

- Check your internet connection
- Try a simpler query
- Some queries may be blocked by DuckDuckGo

### URL Fetch Fails

- Verify the URL is accessible
- Some sites block automated requests
- Try increasing the timeout

### Location Permission Denied

- Browser needs location permission
- IP fallback will be used automatically
- Check browser settings if GPS is needed

### Calculator Errors

- Check expression syntax
- Ensure parentheses are balanced
- Avoid undefined operations (e.g., division by zero)
