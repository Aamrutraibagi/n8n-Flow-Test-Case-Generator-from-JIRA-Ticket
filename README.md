# 📌 AI-Powered Test Case Generator using n8n + JIRA + Groq

## 🚀 Overview

This project is an AI-driven Test Case Generator built utilizing **n8n** (Workflow Automation), the **JIRA Cloud API**, and the **Groq LLM** (AI Agent). 

The system automatically:
- Accepts a JIRA ticket ID via chat
- Validates the ticket format
- Fetches requirement details from JIRA
- Extracts the description
- Sends it to an AI model
- Generates structured test cases in Markdown table format
- Returns the output to the user

## 🎯 Problem Statement

Writing test cases manually from JIRA tickets is time-consuming, repetitive, and prone to human error. This workflow automates the entire process using AI, increasing both speed and accuracy.

## 🏗️ Architecture Flow

```
Chat Trigger
     ↓
Edit Fields (Extract JIRA Key)
     ↓
IF Node (Regex Validation)
     ↓
Get Issue (JIRA API)
     ↓
Set Requirement Text
     ↓
AI Agent (Groq Model)
     ↓
Chat Response
```

## ⚙️ Workflow Breakdown

### 1️⃣ Chat Trigger
- **Node**: When Chat Message Received
- **Purpose**: Captures user input.
- **Example Input**: `SCRUM-3 Check the workflow fetches Jira, builds requirementText, generates table.`

### 2️⃣ Extract JIRA Key
- **Node**: Edit Fields (JavaScript Expression)
- **Expression Used**: `{{ ($json.chatInput || '').trim().split(/\s+/)[0] }}`
- **Explanation**: Grabs the first word (the JIRA ID) from the chat input.

### 3️⃣ Regex Validation
- **Node**: IF
- **Regex Used**: `^[A-Z]+-\d+$`
- **Explanation**: Ensures only valid JIRA IDs (e.g., `SCRUM-3`) are processed.

### 4️⃣ Fetch JIRA Issue
- **Node**: Get an Issue
- **Purpose**: Leverages the JIRA API using the extracted key (`{{ $json.jiraKey }}`) to pull issue details like the description.

### 5️⃣ Extract Requirement Text
- **Node**: Set requirementText (from Jira)
- **Expression**: 
  ```javascript
  {{ typeof $json.fields.description === 'string'
     ? $json.fields.description
     : JSON.stringify($json.fields.description) }}
  ```
- **Explanation**: Handles varying JIRA description formats to ensure a consistent text string output.

### 6️⃣ AI Agent (Groq Model)
- **Purpose**: The requirement text is passed to the AI (`{{ $json.requirementText }}`).
- **System Message**: Instructs the model to return ONLY a clean Markdown table with no explanations, headings, bold text, or HTML.

### 7️⃣ Chat Response Node
- **Purpose**: Sends the AI output (`{{ $json.output }}`) back to the user as a structured Markdown table.

## 🖼️ n8n Workflow
![n8n Flow Screenshot](./workflow.png)

## 🛠️ Tech Stack
- **Automation**: n8n (Self-hosted)
- **API**: JIRA Cloud API
- **AI**: Groq LLM
- **Logic**: JavaScript (Expressions), Regex

## 🚀 How to Run
1. Install n8n.
2. Add JIRA credentials and Groq API key.
3. Import the workflow JSON.
4. Set Chat Trigger to: `Using Response Nodes`.
5. Test with a valid JIRA ID (e.g., `SCRUM-3`).

## 🏆 Why This Project Matters
This project serves as a real-world QA automation architecture showcasing API integration, workflow automation, AI integration, Regex validation, JSON handling, and prompt engineering.
