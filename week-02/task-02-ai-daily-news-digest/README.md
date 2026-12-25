# Task 02 – AI Daily News Digest

## Project Overview

The AI Daily News Digest is an automated workflow built with **n8n** that collects the latest Artificial Intelligence news from multiple sources, removes duplicate articles, uses Google Gemini to analyze and summarize the news, and delivers a daily digest through Email and Telegram.

The main goal is to save time by automatically collecting important AI updates and presenting them in an organized, easy-to-read format.

## Objectives

- Automatically collect AI news from multiple sources.
- Remove duplicate news articles.
- Filter and limit articles for processing.
- Use Google Gemini to generate AI-powered summaries and insights.
- Generate a professional HTML news digest.
- Send the digest through Gmail and Telegram.
- Automate the entire process using a scheduled trigger.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| RSS Feeds | Collect AI news |
| Hacker News API | Retrieve additional technology news |
| Google Gemini | AI-powered news analysis |
| JavaScript | Data processing and formatting |
| Gmail API | Email delivery |
| Telegram Bot API | Telegram notifications |

## Workflow Architecture

The workflow consists of the following stages:

1. **Schedule Trigger:** Starts the workflow automatically according to the configured schedule.
2. **RSS Read Nodes:** Collect news articles from multiple RSS feeds.
3. **HTTP Request:** Retrieves additional news from the Hacker News API.
4. **Split Out:** Extracts individual articles from API results.
5. **Edit Fields:** Standardizes article data.
6. **Merge:** Combines news from different sources.
7. **Remove Duplicates:** Removes repeated articles.
8. **IF:** Filters articles based on the configured conditions.
9. **Limit:** Restricts the number of articles sent for AI analysis.
10. **Gemini:** Analyzes the articles and generates summaries, key developments, industry impact, and takeaways.
11. **JavaScript Processing:** Parses and structures Gemini responses.
12. **HTML Generation:** Creates a formatted daily news digest.
13. **Gmail:** Sends the HTML digest through Gmail API.
14. **Split Telegram Messages:** Divides the digest into smaller messages.
15. **Telegram:** Delivers the news updates through a Telegram bot.

## Key Features

- Automated daily news collection.
- Multiple news sources.
- Duplicate article removal.
- AI-powered summaries and analysis.
- Structured news insights.
- HTML email formatting.
- Telegram notifications.
- Automated workflow execution.

## Project Structure

```text
task-02-ai-daily-news-digest/
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── successful-email.png
│   └── telegram-message.png
│
├── workflow/
│   └── T02-AI-Daily-News-Digest.json
│
└── README.md
```

## Testing and Results

The complete workflow was executed successfully.

The testing confirmed that:

- News articles were collected from the configured sources.
- Duplicate articles were removed.
- Gemini successfully analyzed the selected articles.
- The HTML digest was generated.
- Gmail successfully delivered the email.
- Telegram successfully delivered the news digest in multiple messages.

## How to Import the Workflow

1. Open your n8n instance.
2. Navigate to the Workflows section.
3. Select Import from File.
4. Choose the exported JSON file from the `workflow` folder.
5. Configure your own credentials for RSS/API access, Gemini, Gmail, and Telegram.
6. Review the workflow settings and execute it.

**Note:** Credentials and API keys are not included in the exported workflow. Configure your own credentials before execution.

## Author

**Zahid Bangash**

AI Engineer | Automation | Agentic AI | Generative AI

## Project

MRS Automation Internship – Week 02, Task 02

---

*This project demonstrates how AI and workflow automation can be combined to build an automated news collection, analysis, and distribution system.*