# Week 04 – Social Content Pipeline: AI Draft, Human Approval & LinkedIn Publishing

An AI-powered social media content automation system built with **n8n, Google Gemini, Google Sheets, and LinkedIn**.

The system generates social media content from topics stored in Google Sheets, allows a human to review and approve the generated content, and automatically publishes approved LinkedIn posts.

## 1. Project Explanation

### Problem

Creating social media content manually takes time. Organisations need to write posts, prepare captions, review content, and publish consistently.

### Solution

I developed an AI-powered content pipeline using n8n and Google Gemini. It automatically generates LinkedIn posts and Facebook/Instagram captions from topics stored in Google Sheets.

The system includes human approval before publishing, ensuring that AI-generated content is reviewed before appearing on LinkedIn.

### Workflow Architecture

The project contains two separate workflows.

**Workflow A – Content Draft Generation**

```text
Manual Trigger
      |
      v
Google Sheets - Get Rows
(Status = Idea)
      |
      v
Basic LLM Chain - Gemini
      |
      v
Code Node - Parse JSON
      |
      v
Google Sheets - Update Row
      |
      v
Status = Draft
      |
      v
Human Reviews and Approves
      |
      v
Status = Approved
```

**Workflow B – LinkedIn Publishing**

```text
Schedule Trigger
(Every 30 Minutes)
      |
      v
Google Sheets - Get Rows
(Status = Approved)
      |
      v
Limit - 1 Item
      |
      v
LinkedIn - Create a Post
      |
      +----------------------+
      |                      |
   Success                  Error
      |                      |
      v                      v
Google Sheets           Google Sheets
Update Row              Update Row
      |                      |
      v                      v
Status = Posted         Status = Failed
PostedAt = Now          Note = Error Message
```

## 2. Implementation

### Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI content generation |
| Google Sheets | Content storage and status management |
| LinkedIn API | Publishing posts to LinkedIn |
| JavaScript | Parsing AI-generated JSON |

### Google Sheets Structure

The project uses a Google Sheet named `MRS Week 4 - Social Content Pipeline`.

Sheet tab: `Content`

Columns:

| Column | Purpose |
|---|---|
| Topic | Topic for content generation |
| LinkedInPost | Generated LinkedIn post |
| FBCaption | Generated Facebook/Instagram caption |
| Status | Current content status |
| PostedAt | Date and time of publishing |
| Note | Error or additional information |

### Workflow A – T04 Drafts

**Purpose:** Automatically generate social media content from topics marked as `Idea`.

#### Nodes and Their Functions

**1. Manual Trigger**

Starts Workflow A manually for testing and execution.

**2. Google Sheets – Get Row(s)**

Retrieves topics from the Content sheet where the Status column equals `Idea`.

**3. Basic LLM Chain – Gemini**

Sends the topic to Google Gemini and requests a LinkedIn post and a Facebook/Instagram caption.

**AI Prompt:**

```text
You write for Muslim Revive Skills, a learning organisation. Tone: professional, positive,
respectful. No income promises. No hype words.

Topic: {{ $json.Topic }}

Write: 1) a LinkedIn post under 1200 characters with a hook and 3 short lines, 2) an
Instagram/Facebook caption under 300 characters.

Return ONLY JSON: {"linkedin":"...","caption":"..."}
```

**4. Code in JavaScript**

Parses the JSON response returned by Gemini.

The code uses `try/catch` to handle invalid JSON responses.

- If parsing succeeds, it extracts the LinkedIn post and caption and sets the Status to `Draft`.
- If parsing fails, it sets the Status to `ParseError` and records the error in the Note field.

**5. Google Sheets – Update Row**

Updates the matching Google Sheets row with:

- LinkedInPost
- FBCaption
- Status = Draft

#### Human Approval

After content generation, a human reviews the generated post and caption directly in Google Sheets.

The human can edit the content and change the Status from `Draft` to `Approved`.

No content is published by Workflow A.

---

### Workflow B – T04 Publish

**Purpose:** Automatically publish approved content to LinkedIn.

#### Nodes and Their Functions

**1. Schedule Trigger**

Starts Workflow B automatically every 30 minutes.

**2. Google Sheets – Get Row(s)**

Retrieves rows where Status equals `Approved`.

**3. Limit**

Restricts the workflow to one item per execution to avoid publishing multiple posts at once.

**4. LinkedIn – Create a Post**

Publishes the generated LinkedInPost to the connected LinkedIn account.

Configuration:

- Post As: Person
- Text: `{{ $json.LinkedInPost }}`

**5. Google Sheets – Update Row (Success)**

After successful publishing, updates the matching row:

- Status = Posted
- PostedAt = `{{ $now }}`

**6. Google Sheets – Update Row (Error)**

Handles the LinkedIn node's error output.

Updates the matching row:

- Status = Failed
- Note = LinkedIn posting failed

The LinkedIn node is configured to continue using its error output so that the failure branch can handle the error.

### Facebook and Instagram

The workflow generates a Facebook/Instagram caption, but does not automatically publish it. The caption can be copied and posted manually.

## 3. Documentation and Testing

### How to Import the Workflows

1. Open your n8n instance.
2. Create a new workflow or open the workflow menu.
3. Select Import from File.
4. Import `T04_Workflow_A_Content_Drafts.json`.
5. Repeat the process for `T04_Workflow_B_LinkedIn_Publish.json`.
6. Configure the required Google Sheets and Gemini credentials.
7. Configure the LinkedIn credential for Workflow B.
8. Verify the Google Sheets document and sheet names.
9. Save both workflows.

**Security:** Credentials and access tokens are not included in the exported workflow files. Configure your own credentials after importing.

### Test Results

| Test | Expected Result | Result |
|---|---|---|
| Topic with Status = Idea | AI generates a LinkedIn post and caption | Passed |
| Valid Gemini JSON response | Status becomes Draft | Passed |
| Invalid JSON response | Status becomes ParseError with error details | Passed |
| Human changes Draft to Approved | Row becomes Approved | Passed |
| Workflow B retrieves Approved rows | Approved content is retrieved | Passed |
| Limit node | Only one item is processed | Passed |
| LinkedIn publishing | Post appears on LinkedIn | Passed |
| Successful publishing | Status becomes Posted and PostedAt is updated | Passed |

### Errors and Solutions

**1. Invalid JSON from Gemini**

Problem: AI responses may contain invalid JSON.

Solution: Implemented JavaScript `try/catch` parsing and a ParseError status.

**2. Multiple approved rows**

Problem: More than one row can be ready for publishing.

Solution: Added a Limit node configured to process one item per execution.

**3. Duplicate LinkedIn publishing**

Problem: A previously published row could be selected again if its status is not updated.

Solution: The success branch updates the row to `Posted`.

**4. LinkedIn publishing failure**

Problem: LinkedIn publishing may fail because of authentication or API issues.

Solution: Configured the LinkedIn node's error output and a separate Google Sheets update branch to mark the row as `Failed`.

### Project Limitations

- Facebook and Instagram captions are generated but not automatically published.
- LinkedIn publishing requires valid LinkedIn credentials and API permissions.
- Workflow B processes only one approved row per execution.
- Human review is required before content is approved.
- Expired LinkedIn credentials may require reconnection.

## Project Files

```text
task-04-social-content-pipeline/
│
├── README.md
│
├── workflows/
│   ├── T04_Workflow_A_Content_Drafts.json
│   └── T04_Workflow_B_LinkedIn_Publish.json
│
├── screenshots/
│
├── documentation/
│
└── demo/
```

## Conclusion

This project demonstrates how AI and workflow automation can simplify social media content creation and publishing.

By separating content generation from publishing and including human approval, the system provides a more controlled and organised approach to social media automation.

**Technologies:** n8n | Google Gemini | Google Sheets | LinkedIn | JavaScript

**Project:** MRS AI & Workflow Automation Internship – Week 04