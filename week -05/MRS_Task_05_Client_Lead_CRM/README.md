# MRS Task 05 – AI Client Lead CRM

## Project Overview

The AI Client Lead CRM is an AI-powered lead management and qualification automation system built using Make.com and Google Gemini.

The system automatically receives client inquiries through a webhook, validates lead information, uses Google Gemini to classify leads into Hot, Warm, or Cold categories, and stores valid lead information in Google Sheets.

Based on the AI classification, the system triggers appropriate email notifications and Telegram alerts.

## Technologies Used

- Make.com – Workflow automation
- Google Gemini AI – AI-powered lead classification
- Google Sheets – Lead data storage and tracking
- Gmail – Automated email notifications
- Telegram Bot – Instant lead notifications
- Webhooks – Receive incoming lead information
- JSON – Structured AI response parsing

## Workflow Architecture

The automation consists of the following stages:

### 1. Lead Intake
- Receives incoming client inquiries through a custom webhook.
- Captures lead information such as name, email, company, and message.

### 2. Lead Validation
- Uses a router to separate valid and invalid leads.
- Checks required information and email format.
- Sends an appropriate response for invalid submissions.

### 3. AI Lead Classification
- Google Gemini analyzes the lead information.
- Classifies leads into three categories:
  - **Hot:** Strong buying intent or immediate business requirements.
  - **Warm:** Shows interest but requires further discussion.
  - **Cold:** Weak interest or no clear intention to proceed.

### 4. JSON Processing
- Parses Gemini's structured JSON response.
- Extracts the lead category and classification reason.

### 5. Google Sheets Integration
- Stores valid lead information in Google Sheets.
- Maintains lead records for tracking and management.

### 6. Lead Routing and Notifications

A second router separates leads based on their AI-generated classification.

| Lead Category | Automated Actions |
|---|---|
| Hot Lead | Telegram notification and email notification |
| Warm Lead | Email notification |
| Cold Lead | Email notification |

### 7. Webhook Responses
- Returns appropriate HTTP responses to the incoming webhook.
- Confirms successful processing or reports invalid submissions.

## Project Structure

```text
MRS_Task_05_Client_Lead_CRM/
│
├── README.md
│
├── workflows/
│   └── AI_Client_Lead_Pipeline.blueprint.json
│
└── screenshots/
    ├── workflow-overview.png
    ├── lead-validation.png
    ├── gemini-classification.png
    ├── json-parsing.png
    ├── google-sheets-integration.png
    ├── hot-lead-test.png
    ├── warm-lead-test.png
    ├── cold-lead-test.png
    └── telegram-notification.png
```

## Testing

The workflow was tested using different lead scenarios.

| Test Case | Expected Result | Status |
|---|---|---|
| Hot Lead | Classified as Hot and notifications triggered | Passed |
| Warm Lead | Classified as Warm and routed accordingly | Passed |
| Cold Lead | Classified as Cold and routed accordingly | Passed |
| Invalid Lead | Rejected through validation route | Passed |

## Key Features

- Automated client lead intake.
- AI-powered lead qualification.
- Automatic lead categorization.
- Email validation.
- Google Sheets CRM integration.
- Automated email notifications.
- Instant Telegram notifications.
- Structured JSON processing.
- Separate handling of invalid submissions.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building multi-branch automation workflows.
- Integrating LLMs into business processes.
- Designing AI-powered decision-making systems.
- Working with webhooks and JSON.
- Connecting third-party applications.
- Implementing automated lead qualification.
- Building practical CRM automation solutions.

## Conclusion

This project demonstrates how AI and workflow automation can simplify client lead management by reducing manual qualification, organizing incoming inquiries, and ensuring that business leads are processed and routed automatically.

**Project:** MRS Task 05 – AI Client Lead CRM  
**Automation Platform:** Make.com