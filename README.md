# Order Investigation Agent 📦🤖

A simple, beginner-friendly **ReAct (Reasoning + Acting) Agent** built using **LangChain**, **LangGraph**, and **Groq**. 

This project was built as a hands-on exploration of agentic AI fundamentals: learning how an LLM can evaluate a user query, determine necessary steps, call custom Python tools in sequence, and return an accurate summary based on retrieved information.

---

## 📌 Project Overview

When a customer asks, *"Why is my order delayed?"*, a basic LLM cannot answer because it has no access to internal systems. 

This agent solves that problem by connecting an LLM to custom tools that query mock order and logistics data. It demonstrates multi-step reasoning:
1. It looks up the order to retrieve the tracking ID.
2. It uses that tracking ID to query the shipment status and reason for delay.
3. It combines the information into a clear, natural-language response for the user.

> **Honest Note:** This is an introductory educational project. It uses in-memory mock Python dictionaries to simulate order and shipping databases rather than production database connections or external shipping APIs.

---

## ⚙️ How It Works

```
User Query: "Investigate order 1042 and tell me whether it is delayed and why"
    │
    ▼
[ Agent / LLM ]
    │
    ├── 1. Calls Tool: get_order(1042)
    │      └── Returns: { tracking_id: "TRK-8821", status: "shipped", ... }
    │
    ├── 2. Calls Tool: check_delivery_status("TRK-8821")
    │      └── Returns: { delivery_status: "delayed", reason: "Weather disruption at Kochi Hub" }
    │
    ▼
[ Final Response ]:
"Order 1042 is currently delayed due to weather disruption at the Kochi Hub."
```

---

## 🛠️ Tools Defined

| Tool Name | Input | Description |
|---|---|---|
| `get_order` | `order_id` (int) | Fetches order metadata (status, expected delivery date, tracking ID) from the orders database. |
| `check_delivery_status` | `tracking_id` (str) | Checks shipment progress and delay reasons using the tracking ID. |

---

## 💡 Two Implementations Covered

The notebook includes two ways to run the agent:

1. **LangGraph Prebuilt ReAct Agent (`create_react_agent`)**:
   Uses LangGraph's prebuilt ReAct agent architecture to automatically handle tool execution cycles and visualize the graph workflow.

2. **Manual Tool-Calling Loop**:
   Implements a raw `while` loop using `model.bind_tools()` and LangChain's `ToolMessage` to clearly show step-by-step how tool calling works under the hood.

---

## 🚀 Tech Stack

- **Python** (Jupyter Notebook / Google Colab)
- **LangChain** (Tool abstraction and message schemas)
- **LangGraph** (ReAct agent workflow)
- **LangChain-Groq** (Fast LLM inference via Groq API)

---

## 🏁 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/order-investigation-agent.git
cd order-investigation-agent
```

### 2. Install Dependencies
```bash
pip install langchain langgraph langchain-groq
```

### 3. Set Up Your API Key
Get a free API key from [Groq Console](https://console.groq.com/).

If running locally:
```bash
export GROQ_API_KEY="your-groq-api-key"
```

If running in **Google Colab**:
Store your key in Colab's secret manager under the name `Groq`:
```python
from google.colab import userdata
import os

os.environ['GROQ_API_KEY'] = userdata.get('Groq')
```

### 4. Run the Notebook
Open and execute `Order_Investigation_Agent.ipynb` cell by cell.

---

## 📋 Sample Run

**User Prompt:**
```text
Investigate order 1042 and tell me whether it is delayed and why
```

**Agent Execution:**
1. **Tool Call:** `get_order(order_id=1042)`
   - *Output:* `{'order_id': 1042, 'status': 'shipped', 'expected_delivery': '2026-11-25', 'tracking_id': 'TRK-8821'}`
2. **Tool Call:** `check_delivery_status(tracking_id='TRK-8821')`
   - *Output:* `{'delivery_status': 'delayed', 'reason': 'Weather disruption at Kochi Hub'}`

**Final Agent Answer:**
> Order 1042 is indeed delayed. It was expected to be delivered by 2026-11-25, but the shipment (Tracking ID: TRK-8821) is delayed due to weather disruption at the Kochi Hub.

---

## 🔮 What I Plan to Learn Next

- Connect tools to real databases (SQLite / PostgreSQL) instead of static dictionaries.
- Add conversational memory (`checkpointer` in LangGraph) to support multi-turn customer dialogues.
- Add human-in-the-loop validation for sensitive order actions (e.g., cancellations or refund requests).
