# 🐍 Project 7: Python + n8n Integration — Lead Qualification System

A hybrid automation system combining a custom Python API with n8n, showing how code and no-code tools can work together in a single seamless pipeline.

---

## 📌 What This Project Does

This project builds a complete AI lead qualification system where Python handles the AI logic and n8n handles the automation and delivery — combining the strengths of both tools instead of relying on just one.

1. A form submission triggers an n8n webhook
2. n8n calls a custom Python Flask API
3. The Python API sends the lead data to Groq AI for qualification
4. Python processes the AI's JSON response and handles any errors
5. n8n receives the result, routes it accordingly, saves it to Google Sheets, and sends a Telegram alert

---

## ⚙️ Architecture
Form Submission
↓
n8n Webhook (trigger)
↓
Python Flask API (exposed via ngrok)
↓
Groq API → AI qualification logic
↓
Python → JSON processing + error handling
↓
n8n → receives result, routes it
↓
┌──────────┴──────────┐
Google Sheets Telegram Alert
(logs the lead) (real-time notification)

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| **Python** | Core AI qualification logic, JSON processing, error handling |
| **Flask** | Serves the Python code as a callable API |
| **ngrok** | Exposes the local Flask API to the internet so n8n can reach it |
| **Groq API** | AI lead qualification |
| **n8n** | Webhook trigger, calling the Python API, routing, delivery |
| **Google Sheets** | Logs qualified/unqualified leads |
| **Telegram Bot API** | Sends real-time lead alerts |

---

## 🔀 Division of Responsibilities

**Python handles:**
- AI qualification logic
- JSON processing
- Error handling
- Direct API calls to Groq

**n8n handles:**
- Webhook trigger (receiving the form data)
- Calling the Python API
- Routing results based on qualification outcome
- Saving to Google Sheets
- Sending Telegram alerts

---

## 📷 Screenshots

![n8n Workflow](workflow-screenshot.png)
*n8n workflow calling the Python API*

![Python API Code](python-api-code.png)
*Flask API handling AI qualification logic*

![Telegram Alert](output-telegram.png)
*Real-time lead alert*

![Google Sheet Log](output-googlesheets.png)
*Logged lead results*

---

## 🎯 Key Learning

How to build a Python API that n8n can call directly — combining the flexibility and control of custom code with the speed and visual clarity of no-code automation. This bridges the gap between Phase 2 (n8n) and Phase 3 (Python) of my learning roadmap.

---

## 👤 Author

Built by Abdullah as part of a self-directed AI Automation learning program.
