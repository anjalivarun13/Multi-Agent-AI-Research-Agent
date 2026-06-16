# 🧠 Multi-Agent AI Research System

An AI-powered multi-agent research assistant built using LangChain, Hugging Face LLMs, Tavily Search API, and BeautifulSoup that performs end-to-end automated research:
Search → Read → Write → Critique

The system simulates a real-world AI research workflow where multiple specialized agents collaborate to generate a structured research report with feedback.

---

## 📌 Project Objective

Traditional LLMs alone cannot reliably perform deep research because they lack:
- Real-time web access
- Source verification
- Structured reasoning pipeline

This project solves this by building a multi-agent research system where each agent has a specialized role:

- One agent searches the web
- One agent reads and extracts full content
- One agent writes a structured report
- One agent critiques the output

This ensures better accuracy, depth, and reliability of generated research reports.

---

## 🚀 Key Features

- Multi-Agent Architecture using LangChain
- Real-time web search using Tavily API
- Web scraping using BeautifulSoup
- Structured research report generation
- Automated report evaluation (critic agent)
- Modular tool-based agent design
- End-to-end pipeline orchestration
- Clean separation of agents and tools
- User-Interface using streamlit

---

## 🏗️ System Architecture

```text
User (Streamlit UI)
        │
        ▼
Search Agent (Tavily API)
        │
        ▼
Reader Agent (Web Scraping)
        │
        ▼
Writer Chain (Report Generation)
        │
        ▼
Critic Chain (Evaluation)
        │
        ▼
Streamlit UI (Display Results)
```

---

## 📸 UI Preview

![Home Page](https://github.com/anjalivarun13/Multi-Agent-AI-Research-Agent/blob/main/Screenshot/MA_SS1.png)

![Results](https://github.com/anjalivarun13/Multi-Agent-AI-Research-Agent/blob/main/Screenshot/MA_SS2.png)

![Report](https://github.com/anjalivarun13/Multi-Agent-AI-Research-Agent/blob/main/Screenshot/MA_SS3.png)

![critic](https://github.com/anjalivarun13/Multi-Agent-AI-Research-Agent/blob/main/Screenshot/MA_SS4.png)

---
## 🎥 Live Demo

### Web Application
[Web Application](https://multi-agent-ai-research-agent-anjali.streamlit.app/)

### Video Demonstration
[Video Demo](https://drive.google.com/file/d/1XDG2GRKhoYoWrWYnjtj8Af3Rlj38Lxj8/view?usp=sharing)

---

## 🔄 Workflow Explanation

### Step 1 - Environment Setup
- Create a virtual environment
- Install dependencies from requirements.txt
- Add API keys in .env file:
  - Tavily API Key
  - Hugging Face API Key (if required)

---

### Step 2 - Create Tools (tools.py)

We define two custom tools using the @tool decorator:

- web_search tool
  - Uses Tavily API
  - Fetches real-time search results (title, URL, snippet)

- scrape_url tool
  - Uses Requests + BeautifulSoup
  - Extracts clean readable text from web pages

---

### Step 3 - Create Agents (agent.py)

This is the core of the system.

We build:

- Search Agent
  - Uses create_agent()
  - Uses web_search tool
  - Finds relevant online sources

- Reader Agent
  - Uses create_agent()
  - Uses scrape_url tool
  - Extracts full article content

- Writer Chain
  - Uses Hugging Face LLM (Qwen2.5-7B-Instruct)
  - Converts raw research into structured report

- Critic Chain
  - Evaluates report quality
  - Provides score + feedback

---

### Step 4 - Create Pipeline (pipeline.py)

This acts as the orchestrator (supervisor).

It:
1. Calls Search Agent
2. Passes results to Reader Agent
3. Sends combined data to Writer Chain
4. Sends final report to Critic Chain
5. Stores everything in a shared state dictionary
6. Prints step-by-step execution in terminal

---

### Step 5: 🎯 UI (Streamlit Application)

This project also includes a Streamlit-based user interface to make the multi-agent system interactive and user-friendly.

Instead of running only from terminal, users can:

- Enter a research topic in a text box
- Trigger the full multi-agent pipeline with one click
- View step-by-step execution results
- Read final report and critic feedback in a clean UI

🖥️ Streamlit Features
1. Simple and interactive web UI
2. Real-time pipeline execution display
3. Expandable sections for:
    - Search results
    - Scraped content
    - Final report
    - Critic feedback
4. Easy testing without terminal commands
5. Beginner-friendly interface for non-technical users

---

### Step 6 - Run and Test

Run the system using:

python pipeline.py

Then:
- Enter a research topic
- Watch agents execute step-by-step
- Get a final structured research report
- Receive critic feedback with score

---

## 🧠 Agent Design

### 1. Search Agent
- Tool: web_search
- Role: Finds real-time relevant sources

### 2. Reader Agent
- Tool: scrape_url
- Role: Extracts full article content

### 3. Writer Chain
- Role: Converts research into structured report
- Output format:
  - Introduction
  - Key Findings
  - Conclusion
  - Sources

### 4. Critic Chain
- Role: Evaluates report quality
- Output:
  - Score (out of 10)
  - Strengths
  - Improvements
  - Final verdict

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Programming Language | Python |
| LLM | Hugging Face (Qwen2.5-7B-Instruct) |
| Framework | LangChain |
| Web Search | Tavily API |
| Web Scraping | BeautifulSoup |
| Agent System | LangChain create_agent |
| Environment Management | Python-dotenv |

---

## 📈 Skills Demonstrated

- Multi-Agent System Design
- LangChain Agents & Tools
- Prompt Engineering
- Web Scraping & Data Extraction
- API Integration (Tavily)
- LLM Orchestration
- AI Pipeline Engineering
- Modular Python Architecture

---

## 🔮 Future Enhancements

- Add LangGraph for cyclic agent workflows
- Add memory for agents (conversation + state memory)
- Parallel agent execution
- Add vector database for research storage
- Add auto-refinement loop (critic → writer feedback loop)

---

## ⚠️ Disclaimer

This project is for educational and research purposes only. Web scraping and API usage should comply with respective website policies.

---

## 🙏 Acknowledgements

- LangChain Framework
- Tavily Search API
- Hugging Face (Qwen Models)
- BeautifulSoup
- Open Source AI Community

---

## 👩‍💻 Author

Anjali Varun

GitHub: https://github.com/anjalivarun13

LinkedIn: https://www.linkedin.com/in/anjali-varun/
