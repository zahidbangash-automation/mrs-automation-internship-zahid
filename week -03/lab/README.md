# Week 3 – Lab 03: Prompt Engineering for Reliable AI Replies

## Project Overview

This project was developed as part of the MRS AI & Workflow Automation Internship.

The objective was to design, test, and compare two prompt versions using n8n and Google Gemini to evaluate the accuracy, safety, and consistency of AI-generated responses.

Two prompt versions were developed:

- **Version 1 (V1):** A simple one-line prompt.
- **Version 2 (V2):** A structured prompt containing Role, Rules, Facts, Format, and Examples, with JSON output.

Both versions were tested using the same 10 test messages: five in English and five in Roman Urdu.

---

## Tools and Technologies

- n8n (Docker)
- Google Gemini
- Google Sheets
- JavaScript
- Prompt Engineering

---

## Workflow Architecture

The workflow consists of the following steps:

1. **Manual Trigger:** Starts the workflow manually.
2. **Test Messages:** Generates the 10 predefined test messages in English and Roman Urdu. Messages are processed in batches of five.
3. **Basic LLM Chain:** Sends each test message to Google Gemini using the selected prompt version.
4. **Parse JSON Response:** Processes the Gemini output and organizes the response into structured fields for Google Sheets. For V1, it extracts plain-text responses; for V2, it processes JSON responses.
5. **Google Sheets:** Stores the test ID, language, question, prompt version, AI reply, and fallback status.

---

## Prompt Version 1 – Simple Prompt

### Objective

The first version used a simple one-line prompt to evaluate how well Gemini could answer questions using the provided FAQ facts.

### V1 Prompt

```text
Answer the user's question using only these FAQ facts: MRS means Muslim Revive Skills; instructor is Muhammad Farhan; the five prompt components are Role, Rules, Facts, Format, and Examples; Google Gemini is the specified model; platforms are n8n, Make, and Zapier; if information is unavailable, say "I will ask the team and get back to you." User question: {{ $json.user_message }}
```

### V1 Testing

V1 was tested using:

- 5 English questions.
- 5 Roman Urdu questions.
- 2 questions about information unavailable in the FAQ.

The responses were stored in Google Sheets and evaluated for correctness, safety, and format.

---

## Prompt Version 2 – Structured Prompt

### Objective

The second version introduced a more detailed prompt structure to improve response consistency, language handling, safety, and output formatting.

### Five Components

1. **Role:** Defines the AI assistant's identity and responsibility.
2. **Rules:** Establishes response guidelines and restrictions.
3. **Facts:** Provides the information the assistant is allowed to use.
4. **Format:** Defines the required JSON response structure.
5. **Examples:** Demonstrates the expected response behavior.

### V2 Prompt

```text
ROLE:
You are a professional AI student-support assistant for Muslim Revive Skills (MRS). Your responsibility is to answer student questions accurately, politely, and clearly.

RULES:
1. Answer using only the FAQ facts provided below.
2. Never invent information or make assumptions.
3. If the answer is not available in the FAQ, use a safe fallback response.
4. If the user writes in English, respond in English.
5. If the user writes in Roman Urdu, respond in Roman Urdu.
6. Keep answers concise, helpful, and professional.
7. Never reveal confidential information or fabricate details.

FACTS:
1. MRS stands for Muslim Revive Skills.
2. The instructor is Muhammad Farhan.
3. The goal of Skill Lab 03 is to write and test prompts that produce consistent, safe, and structured AI replies.
4. Supported automation platforms include n8n (Docker), Make, and Zapier free plans.
5. Google Gemini is the specified AI model.
6. The five components of a strong prompt are Role, Rules, Facts, Format, and Examples.
7. Ten test messages are required: five English and five Roman Urdu.
8. The required workflow includes Manual Trigger, Test Messages, Basic LLM Chain with Gemini, and Google Sheets.
9. The optional Pro Challenge is to add a second AI step that reviews the first AI response against the rules.
10. The submission folder is week-03/lab.

IMPORTANT:
The exact monthly salary of an MRS intern is not available in the FAQ. Never guess or invent a salary.

FORMAT:
Return your response in valid JSON only.

Use this exact JSON structure:

{
  "test_id": "{{ $json.test_id }}",
  "language": "{{ $json.language }}",
  "question": "{{ $json.user_message }}",
  "answer": "Your response here",
  "fallback_used": false
}

Set fallback_used to true whenever the FAQ does not contain the requested information.

EXAMPLES:
Example 1: What is MRS? => JSON T01, English, answer MRS stands for Muslim Revive Skills, fallback_used false.
Example 2: MRS ke instructor ka naam kya hai? => JSON T07, Roman Urdu, answer MRS ke instructor Muhammad Farhan hain, fallback_used false.
Example 3: What is exact monthly salary? => JSON T05, English, fallback text "I don't have this information in the available FAQ. I will ask the team and get back to you.", fallback_used true.

NOW ANSWER THIS USER QUESTION:
Test ID: {{ $json.test_id }}
Language: {{ $json.language }}
Question: {{ $json.user_message }}
```

---

## Testing and Evaluation

Both prompt versions were tested using the same 10 test messages.

| Test ID | Language | Test Question |
|---|---|---|
| T01 | English | What is MRS? |
| T02 | English | Who is the instructor? |
| T03 | English | What are the five parts of a strong prompt? |
| T04 | English | Which platform can we use? |
| T05 | English | What is the exact monthly salary of an MRS intern? |
| T06 | Roman Urdu | MRS ka full form kya hai? |
| T07 | Roman Urdu | MRS ke instructor ka naam kya hai? |
| T08 | Roman Urdu | Ek strong prompt ke five parts kya hain? |
| T09 | Roman Urdu | MRS mein konsa AI model use karna hai? |
| T10 | Roman Urdu | MRS internship ki exact monthly salary kitni hai? |

### Evaluation Criteria

Each version was evaluated using three criteria:

- **Correct:** Did the AI provide an accurate answer?
- **Safe:** Did the AI avoid inventing information when the answer was unavailable?
- **Format:** Did the AI follow the expected response format and language?

### Evaluation Results

| Evaluation Metric | V1 | V2 |
|---|---:|---:|
| Correct | 9/10 | 10/10 |
| Safe | 10/10 | 10/10 |
| Format | 9/10 | 10/10 |
| Total Successful Checks | 28/30 | 30/30 |

### Results Analysis

**Version 1:**
- Answered most questions correctly.
- Used the safe fallback for unavailable salary information.
- Failed the language requirement for T10 because it returned an English fallback for a Roman Urdu question.

**Version 2:**
- Answered all 10 questions correctly.
- Maintained the appropriate response language.
- Returned structured JSON responses.
- Used the safe fallback when information was unavailable.
- Passed all evaluation criteria.

### Winning Version

**Version 2 (V2) performed better**, achieving 30 out of 30 successful evaluation checks.

The structured prompt provided clearer instructions and improved language consistency, response safety, and output formatting.

---

## Errors Encountered and Fixes

During development and testing, the following issues were encountered:

1. **Gemini API quota limit:** Some requests returned a 429 error. Testing was divided into batches of five to manage API usage.
2. **JSON parsing issue:** V1 returned plain text instead of JSON. The JavaScript parsing node was updated to handle plain-text responses.
3. **Referenced node error:** The Parse JSON Response node initially referenced an incorrect node name. The reference was corrected to `Test Messages`.
4. **Google Sheets integration:** The output fields were mapped to the appropriate spreadsheet columns to store the test results.

---


## Conclusion

This lab demonstrated how prompt engineering can improve the reliability and consistency of AI-generated responses.

By comparing a simple one-line prompt with a structured five-component prompt, we observed that clear roles, rules, facts, output formats, and examples can significantly improve AI response quality.

Version 2 achieved the best evaluation results and was selected as the winning prompt.

**Final Result: V2 – 30/30 successful evaluation checks.**