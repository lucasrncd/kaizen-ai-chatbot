# 🤖 Kaizen: SHS Expert Guide Chatbot

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![Gemini API](https://img.shields.io/badge/Google_Gemini_3_Flash-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

> **"Kaizen" (改善)** is a Japanese philosophy centered on **continuous, incremental improvement** in quality, efficiency, and learning.

A domain-specific AI assistant built with **Node.js, Express.js, and the Google Gemini 3 Flash API**, strictly grounded in a verified local dataset (`shs_data.txt`) to deliver accurate Senior High School academic, curriculum, and campus navigation guidance for **Luke Joseph Renacido** at **Jesus Reigns Christian Academy (JRCA)**.

---

## 🚀 Overview

General-purpose LLMs often hallucinate or fabricate details when asked specific institutional or personal background questions. **Kaizen** solves this by pairing a lightweight full-stack web architecture with strict prompt-grounding guardrails—answering only from its verified knowledge base (`shs_data.txt`) and transparently declining out-of-scope queries.

---

## ✨ Key Features

- **Strict Prompt-Grounding Guardrails:** Constrains Gemini 3 Flash responses strictly to verified facts inside `shs_data.txt`, eliminating hallucinations on out-of-scope questions.
- **Domain-Specific Knowledge Coverage:**
  - **Curriculum & Academic History:** Details STEM strand subjects across Grades 11–12, enrollment timelines, and graduation milestones.
  - **Achievements & Rankings:** Surfaces academic honors and specialized project rankings.
  - **Campus Navigation:** Provides step-by-step commuting directions from TUP Manila to the JRCA campus.
- **Responsive Messaging Interface:**
  - Renders structured HTML responses with bold headers and clean bullet points for fast readability.
  - Handles asynchronous API requests with a live `"Kaizen is thinking..."` processing indicator and automatic scroll-to-latest behavior.
- **Cloud-Hosted Web Service:** Deployed live on **Render** for continuous, reliable browser access.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Backend:** Node.js, Express.js
- **AI Engine & Guardrails:** Google Gemini 3 Flash (Google AI SDK), Prompt-Grounded Context Injection
- **Deployment:** Render (Web Service)

---

## 📂 Project Structure

```text
kaizen-chatbot/
├── public/
│   ├── index.html    # Main chat interface layout
│   ├── script.js     # Asynchronous API requests, HTML rendering & auto-scroll
│   └── styles.css    # Responsive chat styling and animations
├── server.js         # Express server, prompt guardrails & Gemini API integration
├── shs_data.txt      # Verified local knowledge base
├── .env              # Environment variables & Gemini API key (local only)
└── package.json      # Dependencies and start scripts
