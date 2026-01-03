# Custom Tools

Custom tools extend what your models can do beyond text generation. When a model needs to perform an action—like fetching data, calculating something, or calling an API—it can invoke your custom tools.

## Table of Contents

- [Overview](#overview)
- [Creating a Tool](#creating-a-tool)
- [JavaScript Tools](#javascript-tools)
- [Python Tools](#python-tools)
- [HTTP Tools](#http-tools)
- [Parameters](#parameters)
- [Templates](#templates)
- [Testing](#testing)
- [Management](#management)
- [Examples](#examples)
- [Programmatic Access](#programmatic-access)
- [Security](#security)
- [Best Practices](#best-practices)

## Overview

Vessel supports three types of custom tools:

| Type | Execution | Use Case |
|------|-----------|----------|
| **JavaScript** | Browser | Fast operations, browser APIs, simple transformations |
| **Python** | Backend server | Complex logic, data analysis, any Python library |
| **HTTP** | External API | Third-party services, REST APIs |

## Creating a Tool

1. Navigate to **Tools** in the sidebar
2. Click **Create Custom Tool**
3. Fill in the form:
   - **Name** - Unique identifier (letters, numbers, underscores)
   - **Description** - Explains when the model should use this tool
   - **Parameters** - Define the inputs
   - **Implementation** - Choose JS, Python, or HTTP
   - **Code/Endpoint** - Your logic

4. Test your tool using the **Test** panel
5. Click **Save**

## JavaScript Tools

JavaScript tools run directly in your browser. They execute instantly and have access to browser APIs.

### Structure

```javascript
// Parameters are available via the `args` object
const input = args.parameterName;

// Do your processing
const result = processInput(input);

// Return any JSON-serializable value
return result;
```

### Features

- **Async/Await** - Use `await` for promises
- **Browser APIs** - Access `fetch`, `localStorage`, DOM, etc.
- **No imports** - Write inline code only
- **Instant execution** - No network latency

### Example: Text Formatter

```javascript
// Parameters: { text: string, format: string }

const text = args.text;
const format = args.format || 'uppercase';

switch (format) {
  case 'uppercase':
    return text.toUpperCase();
  case 'lowercase':
    return text.toLowerCase();
  case 'title':
    return text.replace(/\b\w/g, c => c.toUpperCase());
  case 'reverse':
    return text.split('').reverse().join('');
  default:
    return text;
}
```

### Example: Fetch JSON API

```javascript
// Parameters: { url: string }

const response = await fetch(args.url);

if (!response.ok) {
  throw new Error(`HTTP ${response.status}: ${response.statusText}`);
}

const data = await response.json();
return data;
```

## Python Tools

Python tools run on the Vessel backend server. They can use any Python libraries installed on the server.

### Structure

```python
import json
import sys

# Read arguments from stdin
args = json.loads(sys.stdin.read())

# Access parameters
input_value = args['parameterName']

# Process
result = process(input_value)

# Output JSON to stdout
print(json.dumps(result))
```

### Features

- **Any Python library** - Use installed packages
- **30-60 second timeout** - Configurable per tool
- **Stderr captured** - For debugging
- **JSON input/output** - Structured data exchange

### Example: Statistical Analysis

```python
import json
import sys
import statistics

args = json.loads(sys.stdin.read())
numbers = args['numbers']

if not numbers:
    print(json.dumps({'error': 'No numbers provided'}))
    sys.exit(0)

result = {
    'count': len(numbers),
    'sum': sum(numbers),
    'mean': statistics.mean(numbers),
    'median': statistics.median(numbers),
    'min': min(numbers),
    'max': max(numbers)
}

if len(numbers) > 1:
    result['stdev'] = statistics.stdev(numbers)
    result['variance'] = statistics.variance(numbers)

print(json.dumps(result))
```

### Example: File Hash

```python
import json
import sys
import hashlib
import base64

args = json.loads(sys.stdin.read())
text = args['text']
algorithm = args.get('algorithm', 'sha256')

encoders = {
    'md5': lambda t: hashlib.md5(t.encode()).hexdigest(),
    'sha1': lambda t: hashlib.sha1(t.encode()).hexdigest(),
    'sha256': lambda t: hashlib.sha256(t.encode()).hexdigest(),
    'sha512': lambda t: hashlib.sha512(t.encode()).hexdigest(),
    'base64': lambda t: base64.b64encode(t.encode()).decode()
}

if algorithm not in encoders:
    result = {'error': f'Unknown algorithm: {algorithm}'}
else:
    result = {
        'input': text,
        'algorithm': algorithm,
        'output': encoders[algorithm](text)
    }

print(json.dumps(result))
```

## HTTP Tools

HTTP tools call external REST APIs. Configure the endpoint and Vessel handles the request.

### Configuration

| Field | Description |
|-------|-------------|
| **Endpoint** | Full URL (e.g., `https://api.example.com/data`) |
| **Method** | `GET` or `POST` |

### How Parameters Are Sent

- **GET** - Parameters become query string (`?key=value&...`)
- **POST** - Parameters sent as JSON body

### Response

The tool returns the JSON response from the API. If the response isn't JSON, it returns the raw text.

### Example: Weather API

**Endpoint:** `https://api.openweathermap.org/data/2.5/weather`
**Method:** GET

**Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| q | string | Yes | City name |
| appid | string | Yes | API key |
| units | string | No | `metric` or `imperial` |

## Parameters

Parameters define what inputs the model should provide when calling your tool.

### Parameter Fields

| Field | Type | Description |
|-------|------|-------------|
| **name** | string | Parameter identifier (e.g., `query`) |
| **type** | string | Data type (see below) |
| **description** | string | Explains this parameter to the model |
| **required** | boolean | Must the model provide this? |
| **enum** | array | Optional list of allowed values |

### Supported Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text | `"hello world"` |
| `number` | Float/decimal | `3.14` |
| `integer` | Whole number | `42` |
| `boolean` | True/false | `true` |
| `array` | List of items | `[1, 2, 3]` |
| `object` | Nested structure | `{"key": "value"}` |

### Writing Good Descriptions

The description helps the model understand when and how to use the parameter:

```
❌ Bad:  "The input"
✅ Good: "Search query to find relevant articles (e.g., 'climate change effects')"

❌ Bad:  "Format type"
✅ Good: "Output format: 'json' for structured data, 'csv' for spreadsheet, 'text' for plain text"
```

## Templates

Vessel provides 8 starter templates to help you get started.

### JavaScript Templates

| Template | Description |
|----------|-------------|
| **API Request** | Fetch data from REST APIs with error handling |
| **JSON Transform** | Filter, map, and reshape JSON data |
| **String Utilities** | Text manipulation (case, trim, slug, word count) |
| **Date Utilities** | Format dates, timezone conversion, relative time |

### Python Templates

| Template | Description |
|----------|-------------|
| **API Request** | HTTP requests using urllib |
| **Data Analysis** | Statistical calculations (mean, median, std dev) |
| **Text Analysis** | Word frequency, basic sentiment analysis |
| **Hash & Encode** | MD5, SHA256, Base64 encoding |

To use a template:
1. Click **Create Custom Tool**
2. Select a template from the dropdown
3. Customize the code for your needs

## Testing

Always test your tools before saving!

### Using the Test Panel

1. Open the tool editor
2. Click the **Test** tab
3. Enter sample values for each parameter
4. Click **Run Test**
5. View the result or error message

### Test Tips

- Test with edge cases (empty strings, zero, null)
- Test with invalid input to see error handling
- For HTTP tools, ensure the endpoint is accessible
- Check the browser console for JavaScript errors

## Management

### Enabling/Disabling Tools

- **Global Toggle** - Enable/disable all tools at once (Tools page header)
- **Per-Tool Toggle** - Enable/disable individual tools
- Disabled tools are not sent to the model

### Editing Tools

1. Click the **Edit** button on any custom tool
2. Make your changes
3. Test to verify
4. Click **Save**

### Deleting Tools

1. Click the **Delete** button
2. Confirm deletion

**Note:** Deletion is permanent. Export important tools first.

## Examples

### Complete Example: Stock Price Lookup

**Name:** `get_stock_price`

**Description:** Get the current stock price for a ticker symbol. Use this when the user asks about stock prices or market data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| symbol | string | Yes | Stock ticker symbol (e.g., "AAPL", "GOOGL") |

**Implementation:** JavaScript

```javascript
const symbol = args.symbol.toUpperCase();

// Using a free API (replace with your preferred source)
const response = await fetch(
  `https://query1.finance.yahoo.com/v8/finance/chart/${symbol}?interval=1d&range=1d`
);

if (!response.ok) {
  throw new Error(`Failed to fetch stock data for ${symbol}`);
}

const data = await response.json();
const quote = data.chart.result[0];
const meta = quote.meta;

return {
  symbol: meta.symbol,
  name: meta.shortName,
  price: meta.regularMarketPrice,
  previousClose: meta.previousClose,
  change: (meta.regularMarketPrice - meta.previousClose).toFixed(2),
  changePercent: (((meta.regularMarketPrice - meta.previousClose) / meta.previousClose) * 100).toFixed(2) + '%',
  currency: meta.currency,
  exchange: meta.exchangeName
};
```

### Complete Example: Text Translation

**Name:** `translate_text`

**Description:** Translate text between languages. Use when the user asks to translate something.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| text | string | Yes | Text to translate |
| target | string | Yes | Target language code (e.g., "es", "fr", "de") |
| source | string | No | Source language code (auto-detect if not provided) |

**Implementation:** HTTP (POST)

**Endpoint:** `https://libretranslate.com/translate`

## Programmatic Access

Tools are stored in localStorage. You can manage them programmatically:

### Reading Tools

```javascript
const tools = JSON.parse(localStorage.getItem('customTools') || '[]');
console.log(tools);
```

### Adding a Tool

```javascript
const tools = JSON.parse(localStorage.getItem('customTools') || '[]');

const newTool = {
  id: crypto.randomUUID(),
  name: 'my_tool',
  description: 'Does something useful',
  parameters: {
    type: 'object',
    properties: {
      input: {
        type: 'string',
        description: 'The input value'
      }
    },
    required: ['input']
  },
  implementation: 'javascript',
  code: 'return args.input.toUpperCase();',
  enabled: true,
  createdAt: Date.now(),
  updatedAt: Date.now()
};

tools.push(newTool);
localStorage.setItem('customTools', JSON.stringify(tools));

// Reload the page to see changes in UI
location.reload();
```

### Tool Interface

```typescript
interface CustomTool {
  id: string;
  name: string;
  description: string;
  parameters: {
    type: 'object';
    properties: Record<string, {
      type: 'string' | 'number' | 'integer' | 'boolean' | 'array' | 'object';
      description: string;
      enum?: string[];
    }>;
    required: string[];
  };
  implementation: 'javascript' | 'python' | 'http';
  code?: string;           // For JS/Python
  endpoint?: string;       // For HTTP
  httpMethod?: 'GET' | 'POST';
  enabled: boolean;
  createdAt: number;
  updatedAt: number;
}
```

## Security

### JavaScript Tools

- Run in your browser with your session's permissions
- Can access localStorage, cookies, make fetch requests
- **Trust your own code** - you're writing and running it

### Python Tools

- Run on the backend server with server permissions
- 30-60 second timeout prevents runaway processes
- Output truncated to 100KB
- **No sandboxing** - full Python access

### HTTP Tools

- Can call any URL you configure
- Credentials in URLs are visible in tool config
- Use environment variables or secrets management for sensitive data

### Best Practices

1. **Don't store secrets in code** - Use environment variables
2. **Validate inputs** - Check for expected types and values
3. **Handle errors gracefully** - Return useful error messages
4. **Limit scope** - Tools should do one thing well
5. **Test thoroughly** - Especially edge cases

## Best Practices

### Naming

- Use `snake_case` for tool names
- Be descriptive: `get_weather` not `gw`
- Prefix related tools: `stock_price`, `stock_history`, `stock_news`

### Descriptions

Write descriptions that help the model understand:
- **When** to use the tool
- **What** it returns
- **Examples** of valid inputs

```
Good: "Get current weather conditions for a city. Returns temperature,
humidity, and conditions. Example cities: 'London', 'New York', 'Tokyo'"

Bad: "Weather tool"
```

### Error Handling

```javascript
// JavaScript
try {
  const result = await riskyOperation();
  return result;
} catch (error) {
  return { error: error.message, success: false };
}
```

```python
# Python
try:
    result = risky_operation()
    print(json.dumps(result))
except Exception as e:
    print(json.dumps({'error': str(e), 'success': False}))
```

### Performance

- Keep JavaScript tools fast (< 1 second)
- Set appropriate timeouts for Python tools
- Cache results when appropriate
- Batch API calls when possible
