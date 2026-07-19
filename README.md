# Multi-Agent AI Customer Support Routing Engine

A resilient, low-latency, full-stack **Multi-Agent AI** system engineered to automate e-commerce customer support triage. The system features a responsive frontend interface that transmits inquiries to a high-speed local processing gateway, dynamically classifying intent and generating context-targeted resolution scripts in sub-millisecond processing speeds.

## 🚀 The Core Problem Solved
Traditional customer support operations struggle with high manual triaging times. While modern cloud-based LLM APIs offer automated alternatives, they expose production environments to severe operational vulnerabilities:
*   **API Instability & Latency:** Prone to token limits, connection dropouts, and high latency overhead.
*   **Authentication Friction:** Cryptic credential requirements can instantly lock a live app out of its pipeline.
*   **Operational Costs:** Constant external cloud API polling introduces severe transaction expenses for standard, repetitive classification tasks.

**Our Solution:** A completely self-contained, offline **Multi-Agent AI** intent classifier running entirely locally on your machine—delivering **100% uptime, maximum performance speed, and zero cloud operating costs.**

---

## 🛠️ Architecture Overview

The framework is structurally split into three distinct computing layers:

1. **Frontend Interface (`index.html`):** A responsive, dark-mode dashboard styled with Tailwind CSS that allows operators to input customer inquiries, view dynamic application states, and immediately preview generated agent resolutions.
2. **Backend Server Gateway (`main.py`):** An asynchronous FastAPI server acting as a secure endpoint manager running locally on port `8001`. It receives payloads from the client and orchestrates real-time classification execution.
3. **Core Logic Engine (`engine.py`):** A rule-based Natural Language Processing (NLP) text classification system. It normalizes unstructured case data, tokenizes text, and measures feature weight metrics across domain-specific token vectors to assign transactions to the optimal micro-agent.

---

## 📂 Project Directory Structure

```text
Multi agent AI Project/
├── main.py                 # FastAPI backend router & server gateway
├── engine.py               # Local NLP classification logic & micro-agent manager
├── index.html              # Tailwind CSS client-side operator dashboard
└── README.md               # Project documentation manual
