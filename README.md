# Software Testing Knowledge Copilot
Software Testing Knowledge Copilot is a multi-agent assistant that analyzes a corpus of software testing and AI-QA articles and helps users discover relevant content, identify themes, summarize topics, and answer questions about testing practices.
> **Target User Profile:** Associate QA Engineer / Software Tester Trainee  
> **Core Value Proposition:** A secure, deterministic, zero-cloud-cost multi-agent pipeline designed to extract structured QA insights and step-by-step learning paths from a local, read-only 761-entry software testing database without data leakage or hallucinations.

---

## Key Concepts Implemented

This project strictly adheres to spec-driven development guidelines and executes completely within a local, sandboxed environment without requiring third-party LLM APIs.

### 1. Implemented in Code
*   **Multi-Agent System (ADK Framework):** Orchestrates three dedicated agent structures: **Agent 1 (Discovery Engine)**, **Agent 2 (Synthesis Engine)**, and **Agent 3 (Safety Gate)**.
*   **Agent Skills:** Implements discrete, specialized functional tools including **Search Skill** (regex/normalized fragment slicing) and **Summary Skill** (structured markdown text formulation).
*   **Deterministic DAG Orchestration:** Eradicates unpredictable looping. Text tokens move predictably along a one-way execution path: `User Query → Search → Retrieve → Summarize → Validate → Final Response`.
*   **Sandboxing:** Operates entirely over a local, immutable, read-only CSV file mapping (`testinder_dataset.csv`). No external network requests are made during runtime.
*   **Security Features & Guardrails:** Agent 3 acts as an isolated intercept gateway, checking payloads against strict semantic whitelists (`"selenium"`, `"testing"`, `"qa"`) to reject adversarial prompt injections and out-of-bounds requests.
*   **Spec-Driven Development:** Input/Output contracts for every agent node are strictly defined using typed Python runtime objects to guarantee pipeline stability.

### 2. Architectural Design Notes (Theoretical Extensions)
*   **Agent-to-Agent Agreement (A2A):** Documented patterns for data contract handshakes between Node 1 and Node 2.
*   **System 2 Thinking:** Implementation of dynamic confidence thresholds within validation blocks to handle ambiguous search requests safely.

---

## Dataset Profile
The system runs on the **Testinder Software Testing & Test Automation Posts** dataset (comprising 480 large blog posts condensed into 761 distinct text records spanning 2009–2026). It covers real-world technical implementations of:
*   Selenium & Playwright automation setup
*   AI-driven QA paradigms
*   Continuous integration testing workflows

---

## One-Click Execution & Replication Guide

This notebook is optimized for zero-configuration execution. Any external engineer or reviewer can replicate the entire sandboxed test suite execution seamlessly.

### Running on Kaggle (Recommended)
1. Navigate to the public Kaggle Notebook link which is https://www.kaggle.com/code/inderpsingh/software-testing-knowledge-copilot-multiagent
2. Click **Copy & Edit** to open the project workspace in your cloud environment.
3. Ensure the `testinder-software-testing-and-test-automation-posts` dataset is mounted to the notebook inputs.
4. Click **Run All** (Ctrl+Shift+Alt+Q). 

### Local/Alternative Environment Execution
If downloading and running the notebook locally inside a custom Jupyter context, navigate to the public Kaggle dataset link which is https://www.kaggle.com/datasets/inderpsingh/testinder-software-testing-and-test-automation-posts
Place the source dataset in the same directory as the script. The execution path resolution mechanism will automatically fallback gracefully via the following hierarchy:

```python
# Self-healing dataset resolution contract
dataset_path = "/kaggle/input/testinder-software-testing-and-test-automation-posts/testinder_dataset.csv"
if not os.path.exists(dataset_path):
    dataset_path = "/kaggle/input/datasets/inderpsingh/testinder-software-testing-and-test-automation-posts/testinder_dataset.csv"
if not os.path.exists(dataset_path):
    dataset_path = "testinder_dataset.csv" # Local working directory fallback
```

---

## Collateral Resource Ledger

Access the engineering documentation, published literature, and source code assets for this project release across the following target locations:

* Public GitHub Repository: https://github.com/Inder-P-Singh/software-testing-knowledge-copilot.git
* Technical Blog Post: https://fourth-industrial-revolution.blogspot.com/2026/07/software-testing-knowledge-copilot.html
* Video Explainer: FREE Local Multi-Agent Pipeline for Software Testing Quality Assurance | Python MAS Demo (3 min.) https://youtu.be/Xw7A4NK9xdY
* Kaggle Project Writeup: https://kaggle.com/competitions/vibecoding-agents-capstone-project/writeups/software-testing-knowledge-copilot
* Kaggle Runnable Notebook: https://www.kaggle.com/code/inderpsingh/software-testing-knowledge-copilot-multiagent

## Engineering Governance And Contributions

This framework is maintained under a proprietary license protecting its architectural implementation assets. For structural updates regarding custom workflow events, pipeline optimizations, or professional enablement training, please submit inquiries directly to the project lead.

Lead Agentic Engineer: Inder P. Singh
Email Contact: isingh30@gmail.com

```
