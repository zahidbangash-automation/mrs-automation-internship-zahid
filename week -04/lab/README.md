# Week 4 – Skill Lab 04: Error Handling, Retries and Alerts

## Project Overview

This project demonstrates how to implement error handling, automatic retries, error notifications, and error logging using n8n.

The objective is to make automation workflows more reliable by detecting failures, retrying unsuccessful operations, notifying the developer, and recording errors for future debugging.

This project integrates an existing WhatsApp Auto-Reply Assistant with a separate Error Alert workflow.

## Technologies Used

- n8n (Docker)
- WhatsApp
- Green API
- Google Gemini
- Google Sheets
- Gmail
- Telegram
- HTTP Request
- JavaScript

## Project Architecture

The project contains two workflows:

### Workflow 1: W03 – WhatsApp Auto-Reply Assistant

An AI-powered WhatsApp automation system that receives incoming messages, retrieves relevant FAQ information, generates responses, and replies automatically.

**Main nodes and their purposes:**

| Node | Purpose |
|---|---|
| Schedule Trigger | Runs the workflow at scheduled intervals. |
| Config | Stores workflow configuration. |
| HTTP Request | Retrieves incoming WhatsApp notifications through Green API. |
| IF | Checks incoming notification conditions. |
| Filter Incoming Messages | Filters valid incoming messages. |
| Get row(s) in sheet | Retrieves FAQ information from Google Sheets. |
| Prepare FAQ Context | Prepares FAQ information for the AI model. |
| Generate AI Answer | Uses Google Gemini to generate an answer. |
| Final FAQ Matcher | Processes and validates the generated response. |
| Check AI Answer | Determines whether a valid FAQ answer exists. |
| Send FAQ Reply | Sends the FAQ response through WhatsApp. |
| Append row in sheet | Records unanswered questions. |
| Send Fallback Reply | Sends a default response when an answer is unavailable. |
| Alert MRS - Unanswered Question | Sends an email notification to the team. |
| Delete Notification | Deletes the processed Green API notification. |

### Workflow 2: Lab04 – Error Alert

A centralized error-monitoring workflow that captures failures from connected workflows and sends notifications.

**Main components:**

| Component | Purpose |
|---|---|
| Error Trigger | Automatically starts when a connected workflow fails. |
| Telegram Alert | Sends an error notification to Telegram. |
| Google Sheets | Records error information for monitoring and debugging. |

The error log contains:

- Time
- Workflow name
- Node name
- Error message

## Error Handling Implementation

### 1. Error Workflow Configuration

The Lab04 Error Alert workflow is configured as the error workflow for the WhatsApp Auto-Reply Assistant.

When the main workflow encounters an unhandled execution error, the Error Trigger starts the monitoring workflow.

### 2. Retry On Fail

Retry On Fail is configured on relevant HTTP Request and AI nodes.

This allows n8n to retry unsuccessful operations instead of immediately treating temporary failures as permanent.

### 3. Telegram Notifications

When an error occurs, the error workflow sends an alert to Telegram containing relevant execution information.

### 4. Google Sheets Error Logging

The error workflow records important failure information in Google Sheets.

This creates a history of errors that can be reviewed to identify recurring problems.

## Failure Scenarios Tested

Three failure scenarios were intentionally tested during development.

### Case 1: Incorrect API Credentials

**Node:** HTTP Request

**Error:**
Authorization failed – please check your credentials.

**Cause:**
Incorrect Green API authentication information.

**Resolution:**
Restored the correct API URL and authentication configuration.

### Case 2: API Connection Failure

**Node:** HTTP Request

**Error:**
The service refused the connection – perhaps it is offline.

**Cause:**
The external API service was unavailable or refused the connection.

**Resolution:**
Checked the API endpoint and connection availability.

### Case 3: Gemini API Rate Limit

**Node:** Generate AI Answer

**Error:**
The service is receiving too many requests from you.

**Cause:**
The Gemini API reached its request limit.

**Resolution:**
Reviewed API usage and planned to use another available API account or model.

## Testing and Results

The following tests were performed:

| Test | Expected Result | Status |
|---|---|---|
| Known FAQ question | Correct WhatsApp response | Passed |
| Unknown FAQ question | Fallback WhatsApp response | Passed |
| Unknown question logging | Record added to Google Sheets | Passed |
| Unanswered question notification | Email received | Passed |
| Duplicate reply prevention | Only one WhatsApp reply | Passed |
| Incorrect API credentials | Error captured and logged | Tested |
| API connection failure | Error captured and logged | Tested |
| Gemini rate limit | Error captured and logged | Tested |
| Error notification | Telegram alert received | Tested |
| Retry configuration | Automatic retries configured | Completed |

## Project Folder Structure

```text
week-04/
│
└── lab/
    │
    ├── workflows/
    │   ├── whatsapp-auto-reply.json
    │   └── error-alert.json
    │
    ├── screenshots/
    │   ├── 01-whatsapp-workflow.png
    │   ├── 02-error-alert-workflow.png
    │   ├── 03-error-trigger.png
    │   ├── 04-telegram-alert.png
    │   ├── 05-error-log-google-sheets.png
    │   ├── 06-successful-execution.png
    │   └── 07-retry-configuration.png
    │
    └── README.md
```

## How to Run the Project

1. Install and start n8n.
2. Import the WhatsApp Auto-Reply Assistant workflow.
3. Import the Lab04 Error Alert workflow.
4. Configure the required Green API credentials.
5. Configure Google Sheets, Gmail, Telegram, and Gemini integrations.
6. Set Lab04 Error Alert as the error workflow in the main workflow settings.
7. Verify Retry On Fail settings on the relevant nodes.
8. Activate or publish the workflows.
9. Send WhatsApp test messages.
10. Monitor executions, Telegram alerts, and Google Sheets logs.

## Security

- API keys and access tokens are not included in this repository.
- Credentials should be configured securely inside n8n.
- Never upload private credentials, passwords, or authentication tokens to GitHub.

## Learning Outcomes

Through this project, I learned:

- How error handling works in n8n.
- How to configure Error Trigger workflows.
- How to implement automatic retries.
- How to send real-time error notifications through Telegram.
- How to maintain an error log using Google Sheets.
- How to identify and troubleshoot API failures.
- How to improve the reliability of automation workflows.

## Conclusion

This project demonstrates a practical approach to building reliable automation systems using n8n.

By integrating automatic retries, centralized error monitoring, Telegram notifications, and Google Sheets logging, the WhatsApp Auto-Reply Assistant becomes easier to monitor, troubleshoot, and maintain.

**Project:** Week 4 – Skill Lab 04  
**Organization:** Muslim Revive Skills (MRS)  
**Instructor:** Muhammad Farhan