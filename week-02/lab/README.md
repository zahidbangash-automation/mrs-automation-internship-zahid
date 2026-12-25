# Skill Lab 02 – Webhooks, APIs and JSON: How Apps Talk

## Project Overview

This project demonstrates how webhooks, APIs, and JSON work together using n8n.

I built an automated weather workflow that receives a city name through a POST webhook, identifies its geographical coordinates, calls the free Open-Meteo API, processes the weather information, and returns a clean JSON response.

The workflow supports Lahore, Karachi, and Okara. It also handles unsupported city names using an IF node.

## Technologies Used

- **n8n:** Workflow automation platform.
- **Docker:** Running n8n locally.
- **Webhook:** Receiving POST requests.
- **JavaScript:** Processing and formatting data.
- **HTTP Request:** Calling the Open-Meteo API.
- **JSON:** Sending and receiving structured data.
- **Open-Meteo:** Free weather API (no API key required).
- **PowerShell:** Testing webhook requests.

## Workflow Architecture

The workflow follows this structure:

1. Webhook
2. Code in JavaScript
3. IF Node
4. HTTP Request (Open-Meteo API)
5. Code in JavaScript1
6. Respond to Webhook

An additional Respond to Webhook node handles unsupported cities.

## How Each Node Works

### 1. Webhook Node

The Webhook node receives incoming POST requests containing a city name in JSON format.

Example:

```json
{
  "city": "Lahore"
}
```

### 2. Code in JavaScript

This node checks the received city name and maps supported cities to their geographical coordinates.

Supported cities:

- Lahore
- Karachi
- Okara

It also returns an error for unsupported cities.

### 3. IF Node

The IF node checks whether the requested city is supported.

- **True:** Continues to the HTTP Request node.
- **False:** Sends an error response through Respond to Webhook.

### 4. HTTP Request Node

This node calls the Open-Meteo API using the latitude and longitude received from the previous node.

API endpoint:

https://api.open-meteo.com/v1/forecast

It retrieves weather information, including:

- Temperature
- Feels-like temperature
- Humidity
- Weather condition
- Wind speed
- Precipitation
- Current time

### 5. Code in JavaScript1

This node processes the API response and extracts the required weather information.

It formats the data into a clean and readable JSON response.

### 6. Respond to Webhook

This node sends the final weather information back to the application or client that made the original request.

For unsupported cities, the separate Respond to Webhook node returns an error message.

## Testing

I tested the workflow using Windows PowerShell.

### Test 1: Lahore

Input:

```json
{
  "city": "Lahore"
}
```

Result: Successful weather response.

### Test 2: Karachi

Input:

```json
{
  "city": "Karachi"
}
```

Result: Successful weather response.

### Test 3: Okara

Input:

```json
{
  "city": "Okara"
}
```

Result: Successful weather response.

### Test 4: Invalid City

Input:

```json
{
  "city": "WrongCity"
}
```

Result:

```json
{
  "success": false,
  "message": "City not supported",
  "city": "WrongCity"
}
```

The IF node correctly handles unsupported city names.

## How to Test the Workflow

1. Open the workflow in n8n.
2. Click **Listen for test event** on the Webhook node.
3. Open Windows PowerShell.
4. Execute the following command:

```powershell
Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/lab02-weather" -Method POST -ContentType "application/json" -Body '{"city":"Lahore"}'
```

Replace Lahore with Karachi, Okara, or WrongCity to test different scenarios.

## What I Learned

Through this project, I learned:

- How webhooks receive data through POST requests.
- How to send and receive JSON data.
- How APIs communicate with external services.
- How to use HTTP Request nodes in n8n.
- How to process API responses using JavaScript.
- How to implement conditional logic using IF nodes.
- How to test webhooks using PowerShell.
- How to handle invalid input and return appropriate error responses.

## Project Structure

```text
week-02/
│
├── task-02-ai-daily-news-digest/
│
└── lab/
    │
    ├── workflow/
    │   └── workflow.json
    │
    ├── screenshots/
    │   ├── workflow-overview.png
    │   ├── lahore-success.png
    │   ├── karachi-success.png
    │   ├── okara-success.png
    │   └── wrong-city-error.png
    │
    └── README.md
```

## API Documentation

Open-Meteo API Documentation:

https://open-meteo.com/en/docs

n8n Webhook Documentation:

https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/

n8n HTTP Request Documentation:

https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/

## Author

**Zahid Bangash**

AI Engineer | Generative AI | Agentic AI | Automation

GitHub: zahidbangash-automation

---
