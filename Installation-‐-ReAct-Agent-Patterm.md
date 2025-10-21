<div align="center">
<a href="https://fctr.io"><img src="https://fctr.io/images/logo.svg" width="96"></a>
</div>

# Tako ReAct Agent Installation Guide

*Complete setup instructions for testing the new ReAct (Reasoning + Acting) agent*

**Version: 1.1-beta**  
**Branch: feature/one-react-agent**

> **ℹ️ Note:** This guide is for the **experimental ReAct agent** - a single AI agent that thinks and acts like an engineer, reading docs, writing code, testing, and debugging iteratively. This is different from Tako's multi-agent orchestration system.

## Table of Contents
- [What is the ReAct Agent?](#what-is-the-react-agent)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Windows Installation](#windows-installation)
  - [Linux/macOS Installation](#linuxmacos-installation)
- [Running the ReAct Agent](#running-the-react-agent)
  - [Basic Usage](#basic-usage)
  - [Example Queries](#example-queries)
  - [Understanding the Output](#understanding-the-output)
- [Troubleshooting](#troubleshooting)
- [Advanced Configuration](#advanced-configuration)
- [Community Examples](#community-examples)

## What is the ReAct Agent?

The ReAct (Reasoning + Acting) agent is a **single AI agent** that operates differently from Tako's traditional multi-agent system:

### How It Works
1. 🤔 **Reasons** about your query and plans an approach
2. 📚 **Reads** Okta API documentation to understand endpoints
3. 💻 **Writes** Python code to answer your question
4. 🧪 **Tests** the code with sample data (LIMIT 3)
5. 🐛 **Debugs** failures by analyzing errors and retrying
6. ✅ **Iterates** until the code works correctly
7. 📝 **Generates** production-ready script with full data

### Key Benefits
- **Acts like a person**: Thinks through problems step-by-step, debugs itself
- **Works with smaller models**: gemini-2.0-flash, claude-3.5-haiku, gpt-4o-mini
- **Self-correcting**: Sees errors, understands them, and fixes the code
- **Production-ready output**: Generates CSV files you can share

### When to Use ReAct vs Multi-Agent
- **Use ReAct for:** Complex queries requiring API exploration, certificate analysis, or custom reporting
- **Use Multi-Agent for:** Standard queries, web UI experience, hybrid SQL + API mode

## Installation

### Prerequisites

Before you begin installation, ensure you have the following:

* 🐍 **Python 3.9+** - ReAct agent requires Python 3.9 or newer
* 🏢 **Okta tenant with read-only admin access** - You'll need API token with read permissions
* 🤖 **Access to an AI provider** - You'll need at least one of the following:
  * Google Gemini (Vertex AI) - **Recommended: Fast & Cheap**
  * Anthropic Claude
  * OpenAI
  * Azure OpenAI

> **⚠️ Note:** The ReAct agent uses significantly more tokens (~200k-400k per query) compared to the standard multi-agent system. We recommend using cheaper models like gemini-2.0-flash-exp or claude-3.5-haiku.

### Windows Installation

#### 📂 Step 1: Clone the ReAct Agent Branch
```powershell
git clone -b feature/one-react-agent https://github.com/fctr-id/okta-ai-agent
cd okta-ai-agent
```

#### 🐍 Step 2: Set Up Python Virtual Environment
```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# If you get an execution policy error, run this first:
# Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

# Install requirements
pip install -r requirements.txt
```

#### ⚙️ Step 3: Configure Your Environment
```powershell
# Copy the sample environment file
Copy-Item .env.sample .env
```

Edit the `.env` file with your settings:

**Required Configuration:**
```ini
# 🔐 Okta Configuration
OKTA_CLIENT_ORGURL=https://your-okta-domain.okta.com
OKTA_API_TOKEN=your_okta_api_token_here

# 🧠 AI Provider (choose ONE)
AI_PROVIDER=vertex_ai  # or anthropic, openai, azure

# 🌐 Vertex AI Configuration (Recommended - Fast & Cheap)
VERTEX_AI_SERVICE_ACCOUNT_FILE=C:\path\to\your\service-account.json
VERTEX_AI_REASONING_MODEL=gemini-2.0-flash-exp
VERTEX_AI_CODING_MODEL=gemini-2.0-flash-exp
```

**Alternative AI Providers:**

*Anthropic Claude (Fast & Affordable):*
```ini
AI_PROVIDER=anthropic
ANTHROPIC_API_KEY=your_anthropic_api_key_here
ANTHROPIC_REASONING_MODEL=claude-3-5-haiku-20241022
ANTHROPIC_CODING_MODEL=claude-3-5-haiku-20241022
```

*OpenAI (Slower but works):*
```ini
AI_PROVIDER=openai
OPENAI_API_KEY=your_openai_api_key_here
OPENAI_REASONING_MODEL=gpt-4o-mini
OPENAI_CODING_MODEL=gpt-4o-mini
```

**Optional Circuit Breaker Configuration:**
```ini
# Prevents infinite loops (defaults are fine for testing)
REACT_AGENT_MAX_SQL_EXECUTIONS=5
REACT_AGENT_MAX_API_EXECUTIONS=20
REACT_AGENT_MAX_SCHEMA_LOADS=3
REACT_AGENT_MAX_ENDPOINT_FILTERS=10
```

### Linux/macOS Installation

#### 📂 Step 1: Clone the ReAct Agent Branch
```bash
git clone -b feature/one-react-agent https://github.com/fctr-id/okta-ai-agent
cd okta-ai-agent
```

#### 🐍 Step 2: Set Up Python Virtual Environment
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install requirements
pip install -r requirements.txt
```

#### ⚙️ Step 3: Configure Your Environment
```bash
# Copy the sample environment file
cp .env.sample .env
```

Edit the `.env` file with the same configuration as Windows (see above), but use Unix-style paths:
```ini
VERTEX_AI_SERVICE_ACCOUNT_FILE=/path/to/your/service-account.json
```

## Running the ReAct Agent

### Basic Usage

The ReAct agent runs as a command-line tool that generates Python scripts based on your queries.

**Windows:**
```powershell
python scripts\okta_react_agent_test.py "Your query here"
```

**Linux/macOS:**
```bash
python scripts/okta_react_agent_test.py "Your query here"
```

### Example Queries

#### Simple Query (30-60 seconds)
```powershell
python scripts\okta_react_agent_test.py "List all active users"
```

#### Medium Complexity (1-2 minutes)
```powershell
python scripts\okta_react_agent_test.py "Find all SAML applications and their certificate expiry dates"
```

#### Complex Query (2-5 minutes)
```powershell
python scripts\okta_react_agent_test.py "List users who logged in during the last 10 days and fetch all their assigned applications and group memberships"
```

#### Advanced Query (3-5 minutes)
```powershell
python scripts\okta_react_agent_test.py "Find all apps with active certificates, get the certificate expiry dates, and identify which ones expire in the next 90 days"
```

### Understanding the Output

#### Phase 1: Agent Execution
The ReAct agent will show its reasoning process:
```
🤔 Reasoning about query...
📚 Reading Okta API documentation...
💻 Writing test code...
🧪 Testing with sample data (LIMIT 3)...
✅ Test passed! Generating production code...
```

You'll see output like:
```
💾 Generated code saved to: c:\...\okta-ai-agent\src\core\data\okta_query_20251021_143022.py

▶️  To execute the script, run:
   python c:\...\okta-ai-agent\src\core\data\okta_query_20251021_143022.py

📝 TEST SUMMARY
================================================================================
Query: Find all SAML applications and their certificate expiry dates
Status: ✅ SUCCESS
Time taken: 142.3s
Token usage: 236,124 input / 2,850 output / 238,974 total
```

#### Phase 2: Execute Generated Script
Run the generated script to get your actual results:

**Windows:**
```powershell
python src\core\data\okta_query_20251021_143022.py
```

**Linux/macOS:**
```bash
python src/core/data/okta_query_20251021_143022.py
```

This will create a CSV file:
```
Results saved to: c:\...\okta-ai-agent\src\core\data\results_20251021_143025.csv
Total records: 47
```

#### Phase 3: Review Results
Open the CSV file in Excel, Google Sheets, or any text editor:

**Windows:**
```powershell
# Open in default CSV viewer
Invoke-Item src\core\data\results_20251021_143025.csv

# Or view in Excel
Start-Process excel.exe src\core\data\results_20251021_143025.csv

# Or view in Notepad
notepad src\core\data\results_20251021_143025.csv
```

**Linux/macOS:**
```bash
# View with default CSV viewer
open src/core/data/results_20251021_143025.csv  # macOS
xdg-open src/core/data/results_20251021_143025.csv  # Linux

# Or view in terminal
cat src/core/data/results_20251021_143025.csv
```

## Troubleshooting

### Common Issues

#### 🔌 Connection Errors
- Ensure your Okta API token is valid and has read permissions
- Check your `OKTA_CLIENT_ORGURL` format (should be `https://yourdomain.okta.com`)
- Verify internet connection and Okta tenant accessibility
- Test connection: `python -c "from src.core.okta.client.base_okta_api_client import OktaAPIClient; import asyncio; asyncio.run(OktaAPIClient().make_request('/api/v1/users?limit=1', 'GET'))"`

#### 🤖 AI Provider Issues
- **Vertex AI:** Verify service account JSON path is absolute and file exists
- **Anthropic:** Check API key is valid at https://console.anthropic.com/
- **OpenAI:** Verify API key at https://platform.openai.com/api-keys
- Test with a simple query first before complex ones

#### 💾 Database Errors (API-Only Mode)
The ReAct agent automatically falls back to API-only mode if no SQLite database exists. This is **normal** for first-time users.

If you want to enable hybrid mode (faster for some queries):
```powershell
python scripts\fetch_data.py
```

This syncs your Okta data to a local SQLite database.

#### 🐍 Virtual Environment Issues (Windows)

**Error:** "cannot be loaded because running scripts is disabled"
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Error:** "ModuleNotFoundError"
```powershell
# Ensure virtual environment is activated (you should see (venv) in prompt)
.\venv\Scripts\Activate.ps1

# Reinstall requirements
pip install -r requirements.txt
```

#### 🔄 Agent Gets Stuck in Loop

If the agent seems to be retrying too many times:
- Check circuit breaker limits in `.env`
- Lower the values temporarily:
  ```ini
  REACT_AGENT_MAX_SQL_EXECUTIONS=3
  REACT_AGENT_MAX_API_EXECUTIONS=10
  ```
- Try a simpler query first to verify setup

#### 💰 High Token Usage / Cost

The ReAct agent uses more tokens than standard agents (~200k-400k per query). To reduce costs:

**Use cheaper models:**
```ini
# Fastest & Cheapest (~$0.10 per query)
VERTEX_AI_REASONING_MODEL=gemini-2.0-flash-exp

# Affordable & Good (~$0.20 per query)
ANTHROPIC_REASONING_MODEL=claude-3-5-haiku-20241022

# Expensive but accurate (~$1-2 per query)
OPENAI_REASONING_MODEL=gpt-4o
```

### Logs

Check detailed logs for debugging:

**Windows:**
```powershell
# View recent log entries
Get-Content logs\okta_ai_agent.log.5 -Tail 50

# Follow logs in real-time
Get-Content logs\okta_ai_agent.log.5 -Wait
```

**Linux/macOS:**
```bash
# View recent log entries
tail -n 50 logs/okta_ai_agent.log.5

# Follow logs in real-time
tail -f logs/okta_ai_agent.log.5
```

Change log level in `.env` for more details:
```ini
LOG_LEVEL=DEBUG
```

## Advanced Configuration

### Using Different AI Models

Edit `.env` to experiment with different models:

**Fastest & Cheapest (Recommended for Testing):**
```ini
AI_PROVIDER=vertex_ai
VERTEX_AI_REASONING_MODEL=gemini-2.0-flash-exp
VERTEX_AI_CODING_MODEL=gemini-2.0-flash-exp
```

**Best Balance (Speed + Accuracy):**
```ini
AI_PROVIDER=anthropic
ANTHROPIC_REASONING_MODEL=claude-3-5-haiku-20241022
ANTHROPIC_CODING_MODEL=claude-3-5-sonnet-20241022
```

**Most Accurate (Slower + Expensive):**
```ini
AI_PROVIDER=openai
OPENAI_REASONING_MODEL=gpt-4o
OPENAI_CODING_MODEL=gpt-4o
```

### Adjusting Circuit Breaker Limits

Fine-tune the agent's retry behavior:

**Conservative (Faster failures):**
```ini
REACT_AGENT_MAX_SQL_EXECUTIONS=3
REACT_AGENT_MAX_API_EXECUTIONS=10
REACT_AGENT_MAX_SCHEMA_LOADS=2
REACT_AGENT_MAX_ENDPOINT_FILTERS=5
```

**Aggressive (More retries for complex queries):**
```ini
REACT_AGENT_MAX_SQL_EXECUTIONS=10
REACT_AGENT_MAX_API_EXECUTIONS=30
REACT_AGENT_MAX_SCHEMA_LOADS=5
REACT_AGENT_MAX_ENDPOINT_FILTERS=15
```

### Cleaning Up Generated Files

Remove test files after experimentation:

**Windows:**
```powershell
# Remove all generated Python scripts
Remove-Item src\core\data\okta_query_*.py

# Remove all CSV result files
Remove-Item src\core\data\results_*.csv

# Remove specific file
Remove-Item src\core\data\okta_query_20251021_143022.py
```

**Linux/macOS:**
```bash
# Remove all generated Python scripts
rm src/core/data/okta_query_*.py

# Remove all CSV result files
rm src/core/data/results_*.csv

# Remove specific file
rm src/core/data/okta_query_20251021_143022.py
```

## Community Examples

Try these example queries to explore the ReAct agent's capabilities:

### 🎯 User Management Queries
- 👥 "List all active users with their email, status, and last login date"
- 🎯 "Find users who are assigned to more than 5 applications"
- 👤 "Show users without MFA enrolled and their manager information"
- 📊 "Create a report of users by department with their application access count"
- 🛑 "List users deactivated in the last 30 days with their last login date"

### 🔐 Security & Authentication
- 📱 "List all users with PUSH authentication and show their enrolled MFA factors"
- 🔑 "Find all API tokens and check which ones are expired or expiring soon"
- 🔍 "Show users who have access to both Salesforce and Workday applications"
- ⚠️ "Identify users with admin roles and their last authentication timestamp"
- 🔐 "Find all SAML apps and check certificate expiry dates"

### 📱 Application Management
- 📊 "List all applications with their sign-on mode and assigned user count"
- 🔄 "Find applications with no active users in the last 60 days"
- 🎯 "Show OIDC applications and their configured redirect URIs"
- 📈 "Create a report of application assignments by group"
- 🔗 "Find applications that use SAML and show their SSO URLs"

### 📈 Advanced Analytics
- 📊 "Create a comprehensive report showing users, their groups, and assigned applications"
- 🔄 "Analyze group membership overlaps and identify users in multiple privileged groups"
- 📅 "Find users who haven't logged in for 90+ days but have application assignments"
- 🎯 "Generate a security audit report showing MFA enrollment by department"
- 📉 "Analyze application adoption rates by comparing assignments vs. actual usage"

### 🚨 Certificate & Compliance
- 🔐 "Find all SAML apps with certificates expiring in the next 90 days"
- ⚠️ "List applications with expired certificates"
- 📋 "Create a certificate expiry report for all apps with renewal dates"
- 🔍 "Identify apps using self-signed certificates vs. CA-signed certificates"

💡 **Pro Tips for Better Results:**
- Be specific about what data you want (fields, filters, conditions)
- Mention output format preferences (e.g., "sort by date", "group by department")
- For complex queries, break them into logical parts in your description
- The agent learns from your query - more detail = better code

💡 **Want to contribute your own examples?** 
Open an issue or PR on the [feature/one-react-agent branch](https://github.com/fctr-id/okta-ai-agent/tree/feature/one-react-agent).

---

## Performance Expectations

### Execution Times
- **Simple queries** (1-2 API calls): 30-60 seconds
- **Medium queries** (3-5 API calls): 1-2 minutes
- **Complex queries** (6-10 API calls): 2-5 minutes
- **Very complex queries** (10+ API calls): 5-8 minutes

### Token Usage
- **Simple queries**: 100k-200k tokens (~$0.05-0.20)
- **Medium queries**: 200k-300k tokens (~$0.20-0.40)
- **Complex queries**: 300k-500k tokens (~$0.40-1.00)

*Costs assume gemini-2.0-flash-exp ($0.075/$0.30 per 1M tokens). OpenAI costs 10-20x higher.*

### Output Files
- **Generated Python script**: `src/core/data/okta_query_TIMESTAMP.py`
- **CSV results**: `src/core/data/results_TIMESTAMP.csv`
- Both files include timestamps for easy tracking

---

## Feedback & Support

**Found a bug?** Open an issue: https://github.com/fctr-id/okta-ai-agent/issues

**Need help?** Reach out to dan@fctr.io or Slack me in the JAMF/Okta community

**Want to contribute?** PRs welcome on the `feature/one-react-agent` branch!

**Have a query that failed?** Share the query and error logs - it helps improve the agent!

---

🎉 **You're All Set!**
The ReAct agent is now ready to explore your Okta environment with its reasoning and self-debugging capabilities. 
Start with simple queries and gradually explore more complex scenarios as you see how the agent thinks through problems.

---

🌟 © 2025 Fctr. All rights reserved. Made with ❤️ for the Okta community.

*Not affiliated with Okta, Inc.*

<div align="center">
  
**[Back to Main Installation Guide](https://github.com/fctr-id/okta-ai-agent/wiki/Installation)** | 
**[Report Issues](https://github.com/fctr-id/okta-ai-agent/issues)** | 
**[View Source](https://github.com/fctr-id/okta-ai-agent/tree/feature/one-react-agent)**

</div>
