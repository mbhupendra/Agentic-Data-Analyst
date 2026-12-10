# Agentic-Data-Analyst
Multi-agent data analyst built with LangGraph: ask questions about CSV/Excel in plain English. Adds sandboxed code execution, pluggable LLM providers, and a REST API.
diff -ruN '--exclude=assets' a/.dockerignore langgraph_data_analytics_agents-main/.dockerignore
--- a/.dockerignore	1970-01-01 00:00:00.000000000 +0000
+++ b/.dockerignore	2026-12-10 12:49:40.813847823 +0000
@@ -0,0 +1,7 @@
+.env
+.git
+__pycache__/
+*.pyc
+htmlcov/
+tests/
+assets/
diff -ruN '--exclude=assets' a/.env.example langgraph_data_analytics_agents-main/.env.example
--- a/.env.example	1970-01-01 00:00:00.000000000 +0000
+++ b/.env.example	2026-12-10 12:49:40.814812207 +0000
@@ -0,0 +1,8 @@
+# Copy to .env and fill in. Never commit the real .env file.
+OPENAI_API_KEY=sk-...
+
+# Optional: use any OpenAI-compatible provider
+# LLM_MODEL=gpt-4o-mini
+# LLM_BASE_URL=http://localhost:11434/v1   # e.g. Ollama
+# LLM_API_KEY=ollama
+# LLM_TEMPERATURE=0
diff -ruN '--exclude=assets' a/.github/workflows/ci.yml langgraph_data_analytics_agents-main/.github/workflows/ci.yml
--- a/.github/workflows/ci.yml	1970-01-01 00:00:00.000000000 +0000
+++ b/.github/workflows/ci.yml	2026-12-10 12:49:40.816912068 +0000
@@ -0,0 +1,20 @@
+name: CI
+
+on:
+  push:
+  pull_request:
+
+jobs:
+  test:
+    runs-on: ubuntu-latest
+    steps:
+      - uses: actions/checkout@v4
+      - uses: actions/setup-python@v5
+        with:
+          python-version: "3.11"
+          cache: pip
+      - run: pip install -r requirements.txt
+      - name: Compile check
+        run: python -m compileall -q src
+      - name: Sandbox tests
+        run: pytest tests/test_safe_exec.py -o addopts="" -v
diff -ruN '--exclude=assets' a/Dockerfile langgraph_data_analytics_agents-main/Dockerfile
--- a/Dockerfile	2025-06-25 20:11:17.000000000 +0000
+++ b/Dockerfile	2026-12-10 12:49:40.811247036 +0000
@@ -1,4 +1,7 @@
-FROM python:3.11
+FROM python:3.11-slim
+
+ENV PYTHONDONTWRITEBYTECODE=1 \
+    PYTHONUNBUFFERED=1
 
 WORKDIR /app
 
@@ -6,8 +9,14 @@
 RUN pip install --no-cache-dir -r requirements.txt
 
 COPY src ./src
-COPY .env .env
-
-CMD ["uvicorn", "src.api.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
 
+# Run as an unprivileged user. Secrets are passed at runtime (env_file / -e),
+# never baked into the image.
+RUN useradd --create-home appuser
+USER appuser
+
+EXPOSE 8000
+HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
+  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
 
+CMD ["uvicorn", "src.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
diff -ruN '--exclude=assets' a/README.md langgraph_data_analytics_agents-main/README.md
--- a/README.md	2025-06-25 20:11:17.000000000 +0000
+++ b/README.md	2026-12-10 12:49:56.594993662 +0000
@@ -1,319 +1,91 @@
-# Multi-Agent Data Analytics System
+# Agentic Data Analyst
 
-A robust, intelligent multi-agent system for comprehensive data analytics with context-aware query routing, dynamic chart generation, and flexible data exploration. Built with LangGraph, LangChain, and Streamlit.
+Ask questions about a CSV or Excel file in plain English and get answers, filtered tables and charts back. A set of cooperating LLM agents, wired together with LangGraph, decides who should handle each question.
 
-## Overview
+> **Credit:** this project is a derivative of
+> [`abh2050/langgraph_data_analytics_agents`](https://github.com/abh2050/langgraph_data_analytics_agents)
+> by [@abh2050](https://github.com/abh2050). The multi-agent design, the agents and the Streamlit app come from that work. My additions are listed under [What I changed](#what-i-changed).
 
-This system uses a sophisticated swarm of specialized agents with intelligent orchestration to handle complex data analytics tasks:
+## How it works
 
-- **Router Agent**: Intelligently classifies and routes queries to appropriate specialist agents
-- **Query Context Agent**: Expands abbreviations, maps terms to columns, and provides context hints
-- **Memory Agent**: Maintains conversation context and session management
-- **Pandas Agent**: Performs dataframe operations, statistics, and data analysis
-- **Charting Agent**: Creates dynamic visualizations with LLM-driven code generation
-- **Data Search Agent**: Context-aware searching, filtering, and data exploration
-- **Python IDE Agent**: Executes custom Python code for advanced analysis
-- **Coordinator Agent**: Orchestrates multi-agent workflows and result aggregation
-
-## Key Features
-
-### 🧠 Intelligent Query Understanding
-- **Context-Aware Routing**: Automatically routes queries to the most appropriate agent(s)
-- **Abbreviation Expansion**: Understands "hp" → "horsepower", "mpg" → "miles per gallon", etc.
-- **Column Mapping**: Maps query terms to actual dataset columns intelligently
-- **Domain Agnostic**: Works with any CSV/Excel dataset structure
-
-### 📊 Dynamic Visualization
-- **LLM-Driven Chart Generation**: Creates custom Python code for any visualization request
-- **Adaptive Chart Types**: Analyzes data structure to suggest appropriate charts
-- **Base64 Image Output**: Seamless integration with web interfaces
-- **Chart Types**: Bar, line, scatter, histogram, box, pie, heatmap, violin plots, and custom visualizations
-
-### 🔍 Powerful Data Exploration
-- **Context-Enhanced Search**: Uses query context for more accurate results
-- **Flexible Filtering**: Supports all comparison operators and text matching
-- **Statistical Analysis**: Comprehensive dataframe operations and insights
-- **Multi-Step Reasoning**: Chains multiple operations for complex analysis
-
-### 💭 Conversation Memory
-- **Session Persistence**: Maintains context across interactions
-- **Chat-Style Interface**: Natural conversation flow with the system
-- **Query History**: Learns from previous interactions
-- **Multi-Turn Conversations**: Supports follow-up questions and refinements
+```
+question ──► router ──► query-context ──► specialist agent ──► formatter ──► answer
+                                             │
+                                             ├─ pandas   (stats, groupby, missing values)
+                                             ├─ chart    (LLM writes matplotlib code)
+                                             ├─ search   (filter / look up rows)
+                                             └─ python   (free-form analysis, sandboxed)
+```
 
-## Quick Start
+1. The **router** reads the question and picks the right specialist.
+2. The **query-context** agent maps shorthand like "hp" to the real column name.
+3. A **specialist** does the work against the loaded dataframe.
+4. A **memory** component keeps the conversation so follow-ups like "now only for North" work.
 
-### 1. Install Dependencies
-```bash
-pip install -r requirements.txt
-```
+## What I changed
 
-### 2. Set Environment Variables
-```bash
-export OPENAI_API_KEY="your-openai-api-key"
-```
+| Area | Before | Now |
+|------|--------|-----|
+| Code execution | LLM code ran through plain `exec` with `os` in scope | `src/utils/safe_exec.py`: AST allow-list, blocked file/shell/eval access, restricted builtins, timeout, output cap |
+| Dataset in code | `df` was always `None` | `df` is the dataset you uploaded |
+| LLM choice | `gpt-4o-mini` hard-coded in several places | `src/config.py`: pick model and any OpenAI-compatible endpoint via env vars |
+| REST API | One untyped endpoint, no data upload | `/health`, `/api/upload`, validated `/api/message`, size/type checks, proper errors |
+| Docker | Image copied `.env` (leaks your key) and ran as root | Secrets only at runtime, slim image, non-root user, healthcheck |
+| CI | none | GitHub Actions: compile check plus sandbox tests |
+| Tests | n/a | `tests/test_safe_exec.py` (19 cases) |
+
+## Quick start
 
-### 3. Run the Streamlit Web Interface
 ```bash
+git clone <your-repo-url>
+cd <your-repo>
+pip install -r requirements.txt
+cp .env.example .env        # then put your key in .env
 streamlit run streamlit_app.py
 ```
 
-### 4. Or Use Terminal Chat Interface
-```bash
-python chat_interface.py
-```
+Other ways to run it:
 
-### 5. Or Run Demo Conversations
 ```bash
-python demo_chat.py
+python chat_interface.py                                   # terminal chat
+python run.py                                              # REST API on :8000
+docker compose up --build                                  # API in a container
 ```
 
-## App
-https://langgraphdataanalyticsagents.streamlit.app/
-![](https://github.com/abh2050/langgraph_data_analytics_agents/blob/main/assets/1.png)
-![](https://github.com/abh2050/langgraph_data_analytics_agents/blob/main/assets/2.png)
-
-## Agent Architecture & Capabilities
-
-### 🎯 Router Agent
-- **Intent Classification**: Analyzes query to determine appropriate routing
-- **Multi-Agent Coordination**: Can route to multiple agents for complex queries
-- **Fallback Handling**: Graceful handling of ambiguous or unclear requests
-
-### 🧠 Query Context Agent  
-- **Abbreviation Expansion**: hp → horsepower, mpg → miles_per_gallon, etc.
-- **Column Mapping**: Maps query terms to actual dataset columns
-- **Context Hints**: Provides guidance for downstream agents
-- **Domain Analysis**: Understands dataset structure and content
-
-### 💾 Memory & Session Management
-- **Conversation Context**: Maintains chat history and context
-- **Session Persistence**: Tracks user interactions across sessions
-- **Context Formatting**: Prepares responses for UI display
-
-### 🐼 Pandas Agent
-- **DataFrame Operations**: Advanced pandas operations and transformations
-- **Statistical Analysis**: Descriptive statistics, correlations, aggregations
-- **Data Quality**: Missing value analysis, data type validation
-- **Performance Optimization**: Efficient operations on large datasets
-
-### 📈 Charting Agent
-- **Dynamic Code Generation**: LLM creates custom Python plotting code
-- **Intelligent Chart Selection**: Analyzes data to suggest appropriate visualizations
-- **Fallback Charts**: Predefined chart types for reliability
-- **Custom Styling**: Professional styling and formatting
-
-### 🔍 Data Search Agent
-- **Context-Enhanced Search**: Uses QueryContext for improved accuracy
-- **Advanced Filtering**: Multiple operators and complex conditions
-- **Smart Summaries**: Intelligent data summaries and insights
-- **JSON Responses**: Structured output for programmatic use
-
-### 🐍 Python IDE Agent
-- **Code Execution**: Safe execution of custom Python code
-- **Library Access**: pandas, numpy, matplotlib, seaborn pre-loaded
-- **Debugging Support**: Error handling and code analysis
-- **Custom Analysis**: User-defined data transformations and calculations
-
-## Example Queries
-
-### Smart Context Understanding
-- "Which car has the highest hp?" → System understands "hp" = "horsepower" and handles domain mismatch gracefully
-- "Show me top revenue" → Maps to revenue column and creates ranking visualization
-- "What's the avg customer count by region?" → Aggregates and groups data appropriately
-
-### Dynamic Visualizations  
-- "Create a violin plot of customer distribution" → Generates custom matplotlib code
-- "Show revenue vs expenses with trend line" → Creates scatter plot with regression
-- "Make a stacked bar chart of products by region" → Complex multi-dimensional visualization
-
-### Data Exploration
-- "Find records where revenue > 1400 and region = 'North'" → Complex filtering
-- "Show me data summary and missing values" → Comprehensive dataset analysis
-- "What are the correlations between all numeric columns?" → Statistical relationships
-
-### Conversation Flow
-- User: "Show me revenue trends"
-- System: *Creates line chart*
-- User: "Now filter for just Product_A" 
-- System: *Remembers context and filters previous analysis*
+### Using a different model or provider
 
-## System Architecture
-
-```
-┌─────────────────────────────────────────────────────────────┐
-│                    STREAMLIT WEB INTERFACE                 │
-│         File Upload | Chat Input | Results Display         │
-└─────────────────────┬───────────────────────────────────────┘
-                      │ User Query
-                      ▼
-┌─────────────────────────────────────────────────────────────┐
-│                  ORCHESTRATION LAYER                       │
-│    ┌─────────────┐              ┌─────────────────┐        │
-│    │ROUTER AGENT │◄────────────►│COORDINATOR AGENT│        │
-│    │Query Intent │              │Workflow Mgmt    │        │
-│    │Classification│              │Result Aggregation│        │
-│    └─────────────┘              └─────────────────┘        │
-└─────────────────────┬───────────────────────────────────────┘
-                      │
-                      ▼
-┌─────────────────────────────────────────────────────────────┐
-│                CONTEXT & MEMORY LAYER                      │
-│ ┌─────────────┐┌─────────────┐┌─────────────┐┌───────────┐ │
-│ │QUERY CONTEXT││MEMORY AGENT ││CHAT FORMAT  ││TOOL EXEC  │ │
-│ │Abbreviation ││Conversation ││Response     ││Tool Route │ │
-│ │Expansion    ││Context      ││Formatting   ││Execution  │ │
-│ └─────────────┘└─────────────┘└─────────────┘└───────────┘ │
-└─────────────────────┬───────────────────────────────────────┘
-                      │
-                      ▼
-┌─────────────────────────────────────────────────────────────┐
-│               SPECIALIZED AGENTS LAYER                     │
-│┌────────────┐┌────────────┐┌────────────┐┌──────────────┐  │
-││DATA SEARCH ││PANDAS AGENT││CHARTING    ││PYTHON IDE    │  │
-││Text Search ││DataFrame   ││Dynamic     ││Code Execution│  │
-││Filtering   ││Operations  ││Charts      ││Analysis      │  │
-││Context-    ││Statistics  ││LLM Code    ││Debugging     │  │
-││Aware       ││Analysis    ││Generation  ││              │  │
-│└────────────┘└────────────┘└────────────┘└──────────────┘  │
-└─────────────────────────────────────────────────────────────┘
-                      │
-                      ▼
-┌─────────────────────────────────────────────────────────────┐
-│                   DATA & OUTPUT LAYER                      │
-│ ┌─────────────────┐ ┌─────────────────┐ ┌───────────────┐ │
-│ │ DataFrame Mgmt  │ │ Visualizations  │ │ LLM Backend   │ │
-│ │ CSV/Excel       │ │ Base64 Images   │ │ GPT-4o-mini   │ │
-│ │ Session State   │ │ JSON Results    │ │ Intelligence  │ │
-│ └─────────────────┘ └─────────────────┘ └───────────────┘ │
-└─────────────────────────────────────────────────────────────┘
+```bash
+# Local model through Ollama
+LLM_MODEL=llama3.1 LLM_BASE_URL=http://localhost:11434/v1 LLM_API_KEY=ollama streamlit run streamlit_app.py
 ```
 
-### Data Flow
-1. **User Input** → Streamlit UI or Terminal Chat
-2. **Query Routing** → Router classifies intent
-3. **Context Enhancement** → QueryContext expands abbreviations 
-4. **Memory Integration** → Conversation context added
-5. **Agent Processing** → Specialized agents handle requests
-6. **Coordination** → Results aggregated and formatted
-7. **Response Delivery** → Charts, data, analysis displayed
-
-## Major Improvements & Features
-
-### 🎯 **Context-Aware Query Understanding**
-- **QueryContextAgent**: New agent that expands abbreviations (hp → horsepower) and maps query terms to dataset columns
-- **Domain Agnostic**: Works with any CSV structure, not limited to specific domains
-- **Intelligent Routing**: Enhanced router with better query classification
-
-### 📊 **Dynamic Chart Generation** 
-- **LLM-Driven Visualization**: ChartingAgent generates custom Python code for any chart request
-- **Adaptive Charts**: Analyzes dataset structure to suggest appropriate visualizations
-- **Fallback System**: Robust error handling with predefined chart types
-
-### 🧠 **Multi-Agent Orchestration**
-- **LangGraph Integration**: Sophisticated workflow management with conditional routing
-- **Memory Management**: Conversation context maintained across interactions
-- **Coordinator Agent**: Orchestrates complex multi-agent workflows
-
-### 🔧 **Enhanced Data Operations**
-- **Context-Enhanced Search**: DataSearchAgent uses query context for better accuracy
-- **Advanced Pandas Operations**: Comprehensive dataframe manipulation and analysis
-- **Error Recovery**: Graceful handling of domain mismatches and data issues
-
-### 💻 **Multiple Interfaces**
-- **Streamlit Web App**: Modern web interface with file upload and chat
-- **Terminal Chat**: Command-line interface for quick interactions  
-- **Demo Scripts**: Automated demonstrations of system capabilities
-
-## Technology Stack
-
-- **Frontend**: Streamlit (Web), Terminal (CLI)
-- **Agent Framework**: LangGraph + LangChain  
-- **LLM Backend**: OpenAI GPT-4o-mini
-- **Data Processing**: Pandas + NumPy
-- **Visualization**: Matplotlib + Seaborn
-- **Language**: Python 3.8+
+### API example
 
-## Testing & Development
-
-### Running Tests
 ```bash
-# Run all tests with coverage
-pytest --cov=src --cov-report=html
-
-# Run specific test categories  
-pytest tests/test_router_agent.py
-pytest tests/test_charting_agent.py
-pytest tests/test_data_search_agent.py
-
-# Use custom test runner
-python run_tests.py
+curl -F "file=@sales.csv" http://localhost:8000/api/upload
+curl -X POST http://localhost:8000/api/message \
+     -H "Content-Type: application/json" \
+     -d '{"message": "Which region has the highest revenue?"}'
 ```
 
-### Development Setup
-```bash
-# Clone and setup
-git clone <repository>
-cd agent_swarm_analytics
-pip install -r requirements.txt
+## Security note
 
-# Set environment variables
-echo "OPENAI_API_KEY=your-key-here" > .env
+The Python agent executes code written by an LLM. `safe_exec` blocks the obvious dangerous paths, but it is a guardrail, not a true sandbox. If the app is exposed to people you do not trust, run it in the provided Docker container with no secrets other than the LLM key.
 
-# Run tests to verify setup
-pytest
+## Tests
 
-# Start development
-streamlit run streamlit_app.py
-```
-
-### System Validation
 ```bash
-# Test memory and conversation
-python test_memory.py
-
-# Test basic functionality  
-python test_simple.py
-
-# Interactive demo
-python demo_chat.py
+pytest tests/test_safe_exec.py -o addopts=""
 ```
 
-## File Structure
-
-```
-agent_swarm_analytics/
-├── src/
-│   ├── agents/                 # All agent implementations
-│   │   ├── router_agent.py     # Query routing and classification
-│   │   ├── query_context_agent.py  # Context analysis and expansion
-│   │   ├── memory_agent.py     # Conversation memory management
-│   │   ├── charting_agent.py   # Dynamic visualization generation
-│   │   ├── data_search_agent.py # Context-aware data search
-│   │   ├── pandas_agent.py     # DataFrame operations
-│   │   └── python_ide_agent.py # Code execution
-│   ├── langgraph_engine/       # Workflow orchestration
-│   │   └── graph_builder.py    # Agent graph construction
-│   ├── data/                   # Sample datasets
-│   │   └── sample.csv          # Business sample data
-│   └── api/                    # FastAPI backend (optional)
-├── tests/                      # Comprehensive test suite
-├── streamlit_app.py           # Web interface
-├── chat_interface.py          # Terminal chat interface
-├── demo_chat.py              # Demo conversations
-├── architecture_ascii.txt     # System architecture diagram
-└── requirements.txt          # Dependencies
-```
+The older test files from the upstream project are kept, but some of them no longer match the current agent classes and need updating.
 
-## Future Roadmap
+## Roadmap
 
-- **Database Integration**: PostgreSQL, MySQL, MongoDB connectors
-- **Real-time Analytics**: Streaming data processing
-- **ML Integration**: Scikit-learn, TensorFlow model training
-- **Export Features**: PDF reports, Excel dashboards
-- **API Extensions**: RESTful API for external integrations
-- **Performance**: Caching, async processing, parallel execution
+- Replace the thread-based timeout with a subprocess so runaway code can be killed
+- Per-session dataframes instead of one shared dataset
+- Update the legacy tests
 
----
+## Attribution
 
-For detailed technical documentation, see [TESTING.md](TESTING.md) and the architecture diagram in [architecture_ascii.txt](architecture_ascii.txt).
+Original work: [abh2050/langgraph_data_analytics_agents](https://github.com/abh2050/langgraph_data_analytics_agents), (c) its author. The upstream repository did not include a license file when this copy was made, so all rights remain with the original author. If you plan to reuse this beyond personal learning, ask the author or check whether a license has since been added.
diff -ruN '--exclude=assets' a/docker-compose.yml langgraph_data_analytics_agents-main/docker-compose.yml
--- a/docker-compose.yml	2025-06-25 20:11:17.000000000 +0000
+++ b/docker-compose.yml	2026-12-10 12:49:40.812490918 +0000
@@ -1,12 +1,8 @@
-version: "3.9"
 services:
-  agent_swarm:
+  api:
     build: .
     ports:
       - "8000:8000"
     env_file:
       - .env
-    volumes:
-      - .:/app
-
-
+    restart: unless-stopped
diff -ruN '--exclude=assets' a/requirements.txt langgraph_data_analytics_agents-main/requirements.txt
--- a/requirements.txt	2025-06-25 20:11:17.000000000 +0000
+++ b/requirements.txt	2026-12-10 12:49:56.592817398 +0000
@@ -18,4 +18,4 @@
 plotly
 chardet
 scipy
-
+python-multipart
diff -ruN '--exclude=assets' a/src/agents/charting_agent.py langgraph_data_analytics_agents-main/src/agents/charting_agent.py
--- a/src/agents/charting_agent.py	2025-06-25 20:11:17.000000000 +0000
+++ b/src/agents/charting_agent.py	2026-12-10 12:49:22.654429094 +0000
@@ -885,9 +885,8 @@
 """
 
         # Get the LLM to generate the code
-        from langchain_openai import ChatOpenAI
-        import os
-        llm = ChatOpenAI(temperature=0, model='gpt-4o-mini', api_key=os.environ.get('OPENAI_API_KEY'))
+        from config import get_llm
+        llm = get_llm()
         
         code_response = llm.invoke(code_generation_prompt)
         generated_code = code_response.content if hasattr(code_response, 'content') else str(code_response)
diff -ruN '--exclude=assets' a/src/agents/python_ide_agent.py langgraph_data_analytics_agents-main/src/agents/python_ide_agent.py
--- a/src/agents/python_ide_agent.py	2025-06-25 20:11:17.000000000 +0000
+++ b/src/agents/python_ide_agent.py	2026-12-10 12:49:22.655129507 +0000
@@ -26,36 +26,31 @@
         except Exception:
             return {}
 
-# Enhanced Python code execution with pre-loaded data analytics libraries
+# Python code execution with guardrails (see utils/safe_exec.py)
 @tool
 def execute_python_code(code: str) -> str:
     """Executes Python code and returns the output. Use this for data analysis, statistics, calculations, and data transformations.
-    Pre-loaded libraries: pandas (pd), numpy (np), json, os
-    Sample dataset is available at 'src/data/sample.csv'
+    Pre-loaded: pandas (pd), numpy (np), json, and `df` (the currently loaded dataset, if any).
+    Assign your answer to a variable named `result`, or use print().
+    File access, shell access, eval/exec and most imports are blocked for safety.
     """
+    from utils.safe_exec import run_code
+
+    variables = {"pd": pd, "np": np, "json": json, "df": _current_dataframe()}
+    sample_path = 'src/data/sample.csv'
+    if os.path.exists(sample_path):
+        variables['sample_df'] = pd.read_csv(sample_path)
+    return run_code(code, variables=variables).as_text()
+
+
+def _current_dataframe():
+    """Return the dataset uploaded in the UI/API, or None."""
     try:
-        # Pre-load common data science libraries and sample data
-        global_vars = {
-            'pd': pd, 
-            'np': np, 
-            'json': json,
-            'os': os,
-            'df': None  # Will be loaded when needed
-        }
-        
-        # Load sample data if available
-        sample_path = 'src/data/sample.csv'
-        if os.path.exists(sample_path):
-            global_vars['sample_df'] = pd.read_csv(sample_path)
-        
-        local_vars = {}
-        exec(code, global_vars, local_vars)
-        
-        # Return result if explicitly set, otherwise return success message
-        result = local_vars.get('result', 'Code executed successfully')
-        return str(result)
-    except Exception as e:
-        return f"Error executing code: {e}"
+        from agents.pandas_agent import df_manager
+        df = df_manager.get_current_dataframe()
+        return df.copy() if df is not None else None
+    except Exception:
+        return None
 
 @tool
 def load_dataset(file_path: str) -> str:
diff -ruN '--exclude=assets' a/src/agents/query_context_agent.py langgraph_data_analytics_agents-main/src/agents/query_context_agent.py
--- a/src/agents/query_context_agent.py	2025-06-25 20:11:17.000000000 +0000
+++ b/src/agents/query_context_agent.py	2026-12-10 12:49:22.654754316 +0000
@@ -394,10 +394,8 @@
             return f"Original query: {query}\nNote: No dataset loaded for context expansion."
         
         # Create a temporary QueryContextAgent for this analysis
-        from langchain_openai import ChatOpenAI
-        import os
-        
-        llm = ChatOpenAI(temperature=0, model='gpt-4o-mini', api_key=os.environ.get('OPENAI_API_KEY'))
+        from config import get_llm
+        llm = get_llm()
         context_agent = QueryContextAgent(llm)
         
         # Analyze the query
diff -ruN '--exclude=assets' a/src/api/main.py langgraph_data_analytics_agents-main/src/api/main.py
--- a/src/api/main.py	2025-06-25 20:11:17.000000000 +0000
+++ b/src/api/main.py	2026-12-10 12:49:40.805984131 +0000
@@ -1,40 +1,104 @@
-from fastapi import FastAPI, Request
+"""REST API for the analytics agent graph.
+
+Endpoints
+---------
+GET  /health        liveness probe (no LLM call)
+POST /api/upload    upload a CSV/Excel file so agents can analyse it
+POST /api/message   ask a question about the loaded dataset
+"""
+import io
 import sys
-import os
+import uuid
 from pathlib import Path
+from typing import Any, Dict, Optional
 
 # Add parent directory to path for imports
 sys.path.append(str(Path(__file__).parent.parent))
 
-from langgraph_engine.graph_builder import build_agent_graph
+import pandas as pd
 from dotenv import load_dotenv
+from fastapi import FastAPI, File, HTTPException, UploadFile
+from pydantic import BaseModel, Field
 
 load_dotenv()
 
-app = FastAPI()
+from agents.pandas_agent import df_manager  # noqa: E402
+from langgraph_engine.graph_builder import build_agent_graph  # noqa: E402
+
+MAX_UPLOAD_BYTES = 25 * 1024 * 1024  # 25 MB
+ALLOWED_SUFFIXES = {".csv", ".xlsx", ".xls"}
+
+app = FastAPI(title="Agentic Data Analyst API", version="0.2.0")
 graph = build_agent_graph()
 
-@app.post("/api/message")
-async def process(request: Request):
-    body = await request.json()
-    message = body["message"]
-    
-    # Create initial state with query for the new structure
+
+class MessageRequest(BaseModel):
+    message: str = Field(..., min_length=1, max_length=4000)
+    session_id: Optional[str] = None
+
+
+class MessageResponse(BaseModel):
+    session_id: str
+    final_result: str = ""
+    chat_response: Dict[str, Any] = {}
+    agent_outputs: Dict[str, Any] = {}
+    metadata: Dict[str, Any] = {}
+
+
+@app.get("/health")
+def health() -> Dict[str, Any]:
+    return {"status": "ok", "datasets": df_manager.list_dataframes()}
+
+
+@app.post("/api/upload")
+async def upload(file: UploadFile = File(...)) -> Dict[str, Any]:
+    suffix = Path(file.filename or "").suffix.lower()
+    if suffix not in ALLOWED_SUFFIXES:
+        raise HTTPException(400, f"Unsupported file type '{suffix}'. Use CSV or Excel.")
+
+    raw = await file.read()
+    if len(raw) > MAX_UPLOAD_BYTES:
+        raise HTTPException(413, "File too large (max 25 MB).")
+
+    try:
+        buf = io.BytesIO(raw)
+        df = pd.read_csv(buf) if suffix == ".csv" else pd.read_excel(buf)
+    except Exception as exc:  # malformed file
+        raise HTTPException(400, f"Could not parse file: {exc}") from exc
+
+    df_manager.store_dataframe("uploaded_data", df)
+    return {
+        "name": file.filename,
+        "rows": int(df.shape[0]),
+        "columns": [str(c) for c in df.columns],
+    }
+
+
+@app.post("/api/message", response_model=MessageResponse)
+async def process(req: MessageRequest) -> MessageResponse:
+    session_id = req.session_id or str(uuid.uuid4())
     initial_state = {
-        "query": message,
+        "query": req.message,
         "messages": [],
         "current_agent": "",
         "agent_outputs": {},
         "next_agent": "",
         "dataframe_info": {},
-        "has_data": False,
+        "has_data": df_manager.get_current_dataframe() is not None,
         "final_result": "",
         "metadata": {},
-        "iteration_count": 0
+        "iteration_count": 0,
+        "session_id": session_id,
     }
-    
-    # Invoke the graph with the initial state
-    result = graph.invoke(initial_state)
-    return result
-
-
+    try:
+        result = graph.invoke(initial_state)
+    except Exception as exc:
+        raise HTTPException(500, f"Agent graph failed: {exc}") from exc
+
+    return MessageResponse(
+        session_id=session_id,
+        final_result=str(result.get("final_result", "")),
+        chat_response=result.get("chat_response", {}) or {},
+        agent_outputs=result.get("agent_outputs", {}) or {},
+        metadata=result.get("metadata", {}) or {},
+    )
diff -ruN '--exclude=assets' a/src/config.py langgraph_data_analytics_agents-main/src/config.py
--- a/src/config.py	1970-01-01 00:00:00.000000000 +0000
+++ b/src/config.py	2026-12-10 12:49:22.640063312 +0000
@@ -0,0 +1,39 @@
+"""Central configuration for the LLM backend.
+
+Every agent used to build its own ``ChatOpenAI`` with a hard-coded model. Now
+they call :func:`get_llm`, and the model/provider is chosen with environment
+variables, so any OpenAI-compatible endpoint (OpenAI, Groq, OpenRouter, a local
+Ollama or vLLM server, ...) can be used without touching the code.
+
+Environment variables
+---------------------
+LLM_MODEL        model name                       (default: gpt-4o-mini)
+LLM_BASE_URL     OpenAI-compatible API base URL   (default: provider default)
+LLM_API_KEY      API key; falls back to OPENAI_API_KEY
+LLM_TEMPERATURE  sampling temperature             (default: 0)
+"""
+import os
+
+DEFAULT_MODEL = "gpt-4o-mini"
+
+
+def get_settings() -> dict:
+    return {
+        "model": os.getenv("LLM_MODEL", DEFAULT_MODEL),
+        "base_url": os.getenv("LLM_BASE_URL") or None,
+        "api_key": os.getenv("LLM_API_KEY") or os.getenv("OPENAI_API_KEY"),
+        "temperature": float(os.getenv("LLM_TEMPERATURE", "0")),
+    }
+
+
+def get_llm():
+    """Return a chat model configured from the environment."""
+    from langchain_openai import ChatOpenAI
+
+    s = get_settings()
+    kwargs = {"model": s["model"], "temperature": s["temperature"]}
+    if s["api_key"]:
+        kwargs["api_key"] = s["api_key"]
+    if s["base_url"]:
+        kwargs["base_url"] = s["base_url"]
+    return ChatOpenAI(**kwargs)
diff -ruN '--exclude=assets' a/src/langgraph_engine/graph_builder.py langgraph_data_analytics_agents-main/src/langgraph_engine/graph_builder.py
--- a/src/langgraph_engine/graph_builder.py	2025-06-25 20:11:17.000000000 +0000
+++ b/src/langgraph_engine/graph_builder.py	2026-12-10 12:49:22.654970045 +0000
@@ -42,7 +42,8 @@
 
 # Initialize LLM
 try:
-    llm = ChatOpenAI(temperature=0)
+    from config import get_llm
+    llm = get_llm()
     if llm is None:
         raise ValueError("LLM initialization returned None")
 except Exception as e:
diff -ruN '--exclude=assets' a/src/utils/safe_exec.py langgraph_data_analytics_agents-main/src/utils/safe_exec.py
--- a/src/utils/safe_exec.py	1970-01-01 00:00:00.000000000 +0000
+++ b/src/utils/safe_exec.py	2026-12-10 12:49:03.161982785 +0000
@@ -0,0 +1,209 @@
+"""Guard-railed execution of LLM-generated Python.
+
+The Python IDE agent runs code written by a language model. Running that with a
+bare ``exec`` and ``os`` in scope means a single bad prompt can read files, run
+shell commands or leak environment variables.
+
+This module adds layers of defence:
+
+1. Static check (AST): only allow-listed imports, no dunder attribute access,
+   no file/process/network helpers, no ``eval``/``exec``/``open`` and friends.
+2. Restricted builtins plus an ``__import__`` that re-checks the allow-list.
+3. Output capture with a size cap.
+4. A wall-clock timeout.
+
+IMPORTANT: this is a guardrail, not a security boundary. Python cannot be
+sandboxed perfectly from inside Python. For untrusted users, run the whole app
+in a container (see the Dockerfile) with no secrets mounted.
+"""
+
+from __future__ import annotations
+
+import ast
+import builtins
+import threading
+from dataclasses import dataclass
+from typing import Any, Dict, Optional
+
+ALLOWED_IMPORTS = frozenset(
+    {
+        "math",
+        "statistics",
+        "json",
+        "re",
+        "datetime",
+        "collections",
+        "itertools",
+        "functools",
+        "numpy",
+        "pandas",
+        "scipy",
+        "sklearn",
+        "matplotlib",
+        "seaborn",
+    }
+)
+
+BLOCKED_BUILTINS = frozenset(
+    {
+        "eval",
+        "exec",
+        "compile",
+        "open",
+        "input",
+        "globals",
+        "locals",
+        "vars",
+        "getattr",
+        "setattr",
+        "delattr",
+        "breakpoint",
+        "exit",
+        "quit",
+        "help",
+        "memoryview",
+    }
+)
+
+# Attribute names that touch the filesystem, processes or the network.
+BLOCKED_ATTRIBUTES = frozenset(
+    {
+        "read_csv", "read_excel", "read_json", "read_pickle", "read_sql",
+        "read_parquet", "read_html", "read_table", "read_fwf", "read_feather",
+        "read_clipboard", "read_hdf", "read_xml",
+        "to_csv", "to_excel", "to_pickle", "to_parquet", "to_sql", "to_feather",
+        "to_hdf", "to_clipboard", "to_xml",
+        "load", "loadtxt", "genfromtxt", "fromfile", "tofile", "save",
+        "savetxt", "savez", "savez_compressed", "savefig",
+        "system", "popen", "spawn", "fork", "remove", "unlink", "rmdir",
+    }
+)
+
+
+class UnsafeCodeError(ValueError):
+    """Raised when code fails the static safety check."""
+
+
+@dataclass
+class ExecResult:
+    ok: bool
+    output: str = ""
+    result: Any = None
+    error: Optional[str] = None
+
+    def as_text(self) -> str:
+        """Human/LLM friendly summary of the run."""
+        if not self.ok:
+            return f"Error executing code: {self.error}"
+        if self.result is not None:
+            return str(self.result)
+        if self.output:
+            return self.output
+        return "Code executed successfully"
+
+
+def validate_code(code: str) -> ast.AST:
+    """Parse ``code`` and raise :class:`UnsafeCodeError` if it looks unsafe."""
+    try:
+        tree = ast.parse(code)
+    except SyntaxError as exc:
+        raise UnsafeCodeError(f"Syntax error: {exc}") from exc
+
+    for node in ast.walk(tree):
+        if isinstance(node, ast.Import):
+            for alias in node.names:
+                _check_module(alias.name)
+        elif isinstance(node, ast.ImportFrom):
+            if node.level:
+                raise UnsafeCodeError("Relative imports are not allowed")
+            _check_module(node.module or "")
+        elif isinstance(node, ast.Attribute):
+            if node.attr.startswith("_"):
+                raise UnsafeCodeError(f"Access to '{node.attr}' is not allowed")
+            if node.attr in BLOCKED_ATTRIBUTES:
+                raise UnsafeCodeError(f"Use of '.{node.attr}' is not allowed")
+        elif isinstance(node, ast.Name):
+            if node.id in BLOCKED_BUILTINS or node.id == "__import__":
+                raise UnsafeCodeError(f"Use of '{node.id}' is not allowed")
+            if node.id.startswith("__"):
+                raise UnsafeCodeError(f"Access to '{node.id}' is not allowed")
+    return tree
+
+
+def _check_module(name: str) -> None:
+    root = name.split(".")[0]
+    if root not in ALLOWED_IMPORTS:
+        raise UnsafeCodeError(f"Import of '{root}' is not allowed")
+
+
+def _make_import(real_import=builtins.__import__):
+    def guarded_import(name, globals=None, locals=None, fromlist=(), level=0):
+        _check_module(name)
+        return real_import(name, globals, locals, fromlist, level)
+
+    return guarded_import
+
+
+def _build_namespace(variables: Dict[str, Any], out: list, max_chars: int):
+    safe_builtins = {
+        name: getattr(builtins, name)
+        for name in dir(builtins)
+        if name not in BLOCKED_BUILTINS and not name.startswith("__")
+    }
+    safe_builtins["__import__"] = _make_import()
+    # __build_class__ is needed so that `class Foo:` works inside the code.
+    safe_builtins["__build_class__"] = builtins.__build_class__
+    safe_builtins["__name__"] = "__sandbox__"
+
+    written = {"n": 0}
+
+    def safe_print(*args, sep=" ", end="\n", **_ignored):
+        text = sep.join(str(a) for a in args) + end
+        if written["n"] < max_chars:
+            out.append(text)
+            written["n"] += len(text)
+
+    safe_builtins["print"] = safe_print
+    namespace: Dict[str, Any] = {"__builtins__": safe_builtins}
+    namespace.update(variables)
+    return namespace
+
+
+def run_code(
+    code: str,
+    variables: Optional[Dict[str, Any]] = None,
+    timeout: float = 10.0,
+    max_output_chars: int = 5000,
+) -> ExecResult:
+    """Validate and execute ``code``.
+
+    ``variables`` are injected into the namespace (for example ``pd``, ``np``
+    and ``df``). If the code assigns a variable called ``result`` its value is
+    returned in :attr:`ExecResult.result`.
+    """
+    try:
+        tree = validate_code(code)
+    except UnsafeCodeError as exc:
+        return ExecResult(ok=False, error=str(exc))
+
+    out: list = []
+    namespace = _build_namespace(variables or {}, out, max_output_chars)
+    box: Dict[str, Any] = {}
+
+    def target():
+        try:
+            exec(compile(tree, "<agent-code>", "exec"), namespace)
+            box["done"] = True
+        except BaseException as exc:  # noqa: BLE001 - report everything to the agent
+            box["error"] = f"{type(exc).__name__}: {exc}"
+
+    worker = threading.Thread(target=target, daemon=True)
+    worker.start()
+    worker.join(timeout)
+
+    output = "".join(out)[:max_output_chars]
+    if worker.is_alive():
+        return ExecResult(ok=False, output=output, error=f"Timed out after {timeout:g}s")
+    if "error" in box:
+        return ExecResult(ok=False, output=output, error=box["error"])
+    return ExecResult(ok=True, output=output, result=namespace.get("result"))
diff -ruN '--exclude=assets' a/tests/test_safe_exec.py langgraph_data_analytics_agents-main/tests/test_safe_exec.py
--- a/tests/test_safe_exec.py	1970-01-01 00:00:00.000000000 +0000
+++ b/tests/test_safe_exec.py	2026-12-10 12:49:11.066724808 +0000
@@ -0,0 +1,70 @@
+"""Tests for the guard-railed code executor."""
+import sys
+from pathlib import Path
+
+import pandas as pd
+import pytest
+
+sys.path.insert(0, str(Path(__file__).parent.parent / "src"))
+
+from utils.safe_exec import run_code  # noqa: E402
+
+
+def test_returns_result_variable():
+    res = run_code("result = 2 + 2")
+    assert res.ok and res.result == 4
+
+
+def test_captures_print_output():
+    res = run_code("print('hello')")
+    assert res.ok and res.output.strip() == "hello"
+    assert res.as_text().strip() == "hello"
+
+
+def test_injected_dataframe_is_usable():
+    df = pd.DataFrame({"a": [1, 2, 3]})
+    res = run_code("result = int(df['a'].sum())", variables={"df": df, "pd": pd})
+    assert res.ok and res.result == 6
+
+
+def test_allowed_import_works():
+    res = run_code("import math\nresult = math.sqrt(16)")
+    assert res.ok and res.result == 4.0
+
+
+@pytest.mark.parametrize(
+    "code",
+    [
+        "import os",
+        "import subprocess",
+        "from os import path",
+        "import sys",
+        "open('/etc/passwd')",
+        "eval('1+1')",
+        "exec('x=1')",
+        "__import__('os')",
+        "().__class__.__bases__",
+        "import pandas as pd\npd.read_csv('/etc/passwd')",
+        "import pandas as pd\npd.DataFrame().to_csv('x.csv')",
+        "getattr(object, 'x')",
+    ],
+)
+def test_dangerous_code_is_blocked(code):
+    res = run_code(code)
+    assert not res.ok
+    assert "not allowed" in res.error
+
+
+def test_runtime_error_is_reported_not_raised():
+    res = run_code("1 / 0")
+    assert not res.ok and "ZeroDivisionError" in res.error
+
+
+def test_timeout():
+    res = run_code("while True:\n    pass", timeout=0.3)
+    assert not res.ok and "Timed out" in res.error
+
+
+def test_output_is_capped():
+    res = run_code("for i in range(100000):\n    print('x' * 50)", max_output_chars=200)
+    assert res.ok and len(res.output) <= 200
