# Multi-Agent Research System

## Overview

The Multi-Agent Research System is an AI-powered application that automates the complete research workflow using multiple specialized agents. The system gathers information from the web, extracts relevant content, generates detailed research reports, and evaluates the quality of the generated output.

This project demonstrates how multiple AI agents can collaborate to perform complex tasks more effectively than a single LLM.

---

## Features

* Live web search using Tavily Search API
* Intelligent content extraction from websites
* Multi-agent workflow architecture
* Automated research report generation
* AI-based report review and scoring
* Streamlit-based user interface
* Modular and scalable project structure

---

## Agent Architecture

### Search Agent

Responsible for searching the web and retrieving relevant information from reliable sources.

### Reader Agent

Extracts and processes content from web pages using BeautifulSoup.

### Writer Agent

Generates structured and detailed research reports based on collected information.

### Critic Agent

Reviews the generated report, evaluates quality, and provides feedback and scoring.

---

## Workflow

User Query
→ Search Agent
→ Reader Agent
→ Writer Agent
→ Critic Agent
→ Final Research Report

---

## Technologies Used

* Python
* LangChain
* OpenAI API
* Tavily Search API
* BeautifulSoup
* Streamlit
* Requests
* Pydantic

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/multi-agent-system.git
cd multi-agent-system
```

### Create Virtual Environment

```bash
uv venv
```

### Activate Environment

Windows:

```bash
.venv\Scripts\Activate.ps1
```

### Install Dependencies

```bash
uv pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

---

## Run Application

```bash
streamlit run app.py
```

---

## Learning Outcomes

Through this project, the following concepts were implemented and explored:

* AI Agents and Agentic AI Systems
* Multi-Agent Collaboration
* LangChain Framework
* Web Search Integration
* Web Scraping with BeautifulSoup
* Prompt Engineering
* Research Report Generation
* AI-Based Evaluation Pipelines
* Streamlit Application Development

---

## Future Enhancements

* PDF Report Export
* Multi-Source Verification
* Agent Memory Integration
* RAG-Based Knowledge Retrieval
* Research History Tracking
* Advanced Visualization Dashboard

---

## Author

Preethi Kumari

AI | Machine Learning | Data Science | Agentic AI Developer

