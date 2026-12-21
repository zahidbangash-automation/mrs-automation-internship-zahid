# Task 01: Application Intake Automation

**Internship:** MRS Automation Internship  
**Week:** 01  
**Task:** 01 – Application Intake: Form to Sheet to Confirmation Email  
**Platform:** n8n (Self-hosted using Docker)

---

## 1. Project Overview

This project automates the application intake process for the MRS Internship Program using n8n.

Whenever a candidate submits an application through Google Forms, their information is automatically collected in Google Sheets, validated, and processed.

Depending on the validity of the applicant's email address, the workflow either sends a confirmation email or marks the application as invalid.

The purpose of this automation is to reduce manual work, improve efficiency, and ensure proper application tracking.

## 2. Technologies Used

- **n8n:** Workflow automation and orchestration.
- **Docker:** Running n8n locally.
- **Google Forms:** Collecting applicant information.
- **Google Sheets:** Storing and managing application records.
- **Gmail API:** Sending automated confirmation emails.

## 3. Workflow Architecture

The automation follows this process:

1. **Google Sheets Trigger:** Detects newly added application records.
2. **Edit Fields:** Prepares and organizes applicant information.
3. **IF Node:** Checks whether the applicant's email address is valid.
4. **Gmail Node:** Sends an automated confirmation email to valid applicants.
5. **Update Row in Sheet:** Updates the applicant's status to `done` after successful email delivery.
6. **Error Handling:** If email delivery fails, the workflow updates the application status to `email_failed`.
7. **Invalid Email Handling:** Invalid email addresses are not sent to Gmail. Their application status is updated to `Invalid`.

## 4. Application Status

The workflow uses the following status values:

| Status | Description |
|---|---|
| done | Confirmation email successfully sent. |
| Invalid | Applicant provided an invalid email address. |
| email_failed | Email delivery failed. |

## 5. Screenshots

Screenshots demonstrating the workflow and its execution are available in the `screenshots/` directory.

| Screenshot | Description |
|---|---|
| workflow-overview.png | Complete n8n workflow architecture. |
| successful-email.png | Successful confirmation email delivery. |
| invalid-email.png | Invalid email validation and handling. |
| google-sheet-status.png | Application statuses updated in Google Sheets. |

## 6. Project Structure

```text
task-01-application-intake/
│
├── workflow/
│   └── task-01-application-intake.json
│
├── screenshots/
│   ├── workflow-overview.png
│   ├── successful-email.png
│   ├── invalid-email.png
│   └── google-sheet-status.png
│
└── README.md
```

## 7. Testing

The workflow was tested using multiple application records, including:

- Valid email addresses.
- Invalid email addresses.
- Multiple applicant submissions.
- Successful confirmation email delivery.
- Automatic status updates in Google Sheets.

### Test Results

The workflow successfully processed the test applications.

- Valid applications received automated confirmation emails.
- Invalid email addresses were identified and marked as `Invalid`.
- Successful email deliveries were marked as `done`.
- Application records were updated automatically.

## 8. Conclusion

This task demonstrates how n8n can automate a real-world application intake process by integrating Google Forms, Google Sheets, and Gmail.

The workflow successfully handles application collection, email validation, automated notifications, and application status tracking.

**Task Status:** Completed