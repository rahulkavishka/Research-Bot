# 🕵️‍♂️ Research Bot - AI Market Analyst

![n8n](https://img.shields.io/badge/Built_With-n8n-orange?style=for-the-badge)
![SerpApi](https://img.shields.io/badge/Search-SerpApi-black?style=for-the-badge)
![LangChain](https://img.shields.io/badge/Logic-LangChain_Tools-green?style=for-the-badge)

## 📖 Overview
The **Deep Research Agent** is an autonomous intelligence engine designed to perform real-time web analysis. It acts as a personal research assistant, capable of browsing the live internet to answer complex questions that go beyond an LLM's training data cutoff.

![system](https://res.cloudinary.com/dagj9begy/image/upload/f_auto,q_auto/v1766418230/1_zfmxux.png)

Using an **Agentic Workflow**, the system autonomously formulates search queries, parses search results (via SerpApi), reads multiple sources, and synthesizes a cited executive report for the user.

## 🧠 How It Works
This project utilizes the **"Tools Agent"** architecture (Function Calling):

1.  **User Request:** "Compare the latest Tesla Model Y vs. Audi Q4 e-tron."
2.  **Reasoning Loop:** The AI analyzes the request and realizes it needs external data.
3.  **Tool Execution:** It calls the **SerpApi Tool** with specific search queries (e.g., "Tesla Model Y Juniper specs 2025").
4.  **Synthesis:** It reads the search snippets, filters for relevance, and compiles a final answer.
5.  **Citation:** The final response includes source URLs to verify claims.

## 🚀 Capabilities
* **Real-Time Intelligence:** Can answer questions about events that happened *today* (breaking news, stock prices, product releases).
* **Source Transparency:** Cites sources for its claims, reducing the risk of AI hallucination.
* **Multi-Step Reasoning:** Capable of performing multiple searches if the initial result is insufficient.

## 🛠️ Tech Stack
* **Platform:** n8n
* **Search Engine:** SerpApi (Google Search API)
* **Model:** OpenAI GPT-4o (Configured as a Tools Agent)
* **Interface:** Telegram
