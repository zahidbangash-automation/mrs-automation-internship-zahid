# Task 03 – AI-Powered WhatsApp FAQ Assistant

An automated WhatsApp FAQ Assistant built using **n8n, Google Gemini, Google Sheets, and Green API**. The system automatically responds to customer questions using an FAQ database and handles unanswered questions through fallback responses and email notifications.

---

## Project Overview

The purpose of this project is to automate customer support for MRS (AI and Workflow Automation Learning Platform).

When a customer sends a WhatsApp message, the workflow retrieves the FAQ database from Google Sheets, uses Google Gemini to identify the relevant answer, and automatically replies to the customer.

If a question is not covered by the FAQ database, the workflow sends a fallback response, records the unanswered question in Google Sheets, and notifies the MRS team through Gmail.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered FAQ matching |
| Google Sheets | FAQ database and unanswered question storage |
| Green API | WhatsApp integration |
| Gmail | Email notifications |

---

## Workflow Architecture

The workflow consists of the following components:

### 1. Schedule Trigger
Starts the workflow and initiates the notification-checking process.

### 2. Config
Stores the configuration values required for API connections, including Green API credentials.

### 3. HTTP Request
Connects with Green API to retrieve incoming WhatsApp notifications.

### 4. If
Checks whether the notification was successfully received.

### 5. Filter Incoming Messages
Filters incoming notifications and processes valid WhatsApp text messages.

### 6. Get Row(s) in Sheet
Retrieves the FAQ questions and answers from Google Sheets.

### 7. Prepare FAQ Context
Combines the FAQ records into a structured text context for the AI model.

### 8. Generate AI Answer
Uses Google Gemini to understand the customer's question and identify the relevant FAQ answer.

### 9. Final FAQ Matcher
Validates the AI-generated response and returns the final answer along with the customer's question and matched FAQ question.

### 10. Check AI Answer
Checks whether the generated answer contains `NOT_FOUND`.

- False Branch: Sends the matched FAQ answer.
- True Branch: Handles unanswered questions.

### 11. Send FAQ Reply
Sends the correct FAQ answer to the customer through WhatsApp using Green API.

### 12. Append Row in Sheet
Records unanswered customer questions in Google Sheets for future FAQ improvements.

### 13. Send Fallback Reply
Sends a predefined fallback message when the customer's question is not available in the FAQ database.

### 14. Alert MRS – Unanswered Question
Sends an email notification to the MRS team about unanswered customer questions.

### 15. Delete Notification
Deletes the processed notification from Green API to prevent duplicate processing.

---

## How It Works

### Scenario 1: FAQ Question

**Customer Message:**
Do I need a laptop?

**AI Response:**
Yes, a laptop is recommended.

The workflow retrieves the FAQ database, identifies the matching question, and sends the corresponding answer through WhatsApp.

### Scenario 2: Unanswered Question

**Customer Message:**
Does MRS provide international scholarships?

**AI Result:**
NOT_FOUND

The workflow identifies that the question is not covered by the FAQ database and:

1. Sends a fallback response to the customer.
2. Records the unanswered question in Google Sheets.
3. Sends an email notification to the MRS team.

---

## Project Folder Structure

```text
task-03-whatsapp-auto-reply/
│
├── workflow/
│   └── T03-WhatsApp.json
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── faq-response.png
│   ├── fallback-response.png
│   └── google-sheet-record.png
│
│
└── README.md
```

---

## Testing

The workflow was tested using different customer questions.

| Test Case | Expected Result |
|---|---|
| What is MRS? | Correct FAQ answer |
| Do I need a laptop? | Correct FAQ answer |
| Will I receive a certificate? | Correct FAQ answer |
| Does MRS provide international scholarships? | Fallback response |
| Unanswered question | Recorded in Google Sheets |
| Unanswered question | Email notification sent |

---

## Key Features

- Automated WhatsApp customer support.
- AI-powered FAQ matching using Gemini.
- Google Sheets-based FAQ management.
- Automatic fallback handling.
- Unanswered question tracking.
- Gmail notifications.
- Automated notification cleanup.

---

## Setup Requirements

To run this workflow, you need:

1. An n8n instance.
2. A Green API account and authorized WhatsApp instance.
3. A Google account with Google Sheets access.
4. A Google Gemini API key.
5. Gmail credentials for email notifications.

Configure your credentials and update the workflow settings before execution.

**Security Note:** Never upload API keys, access tokens, passwords, or other sensitive credentials to GitHub.

---

## Project Status

**Status:** Completed

**Program:** MRS Automation Internship

**Week:** 03

**Task:** 03 – WhatsApp FAQ Assistant