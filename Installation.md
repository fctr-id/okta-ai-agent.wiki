<div align="center">
<a href="https://fctr.io"><img src="https://fctr.io/images/logo.svg" width="96"></a>
</div>

# Okta AI Agent Installation Guide

This wiki provides comprehensive instructions for installing, configuring, and using the Okta AI Agent.

## Table of Contents
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Option 1: Standard Installation](#option-1-standard-installation)
  - [Option 2: Docker Installation](#option-2-docker-installation)
- [Running the Agent](#running-the-agent)
  - [Web Interface](#web-interface)
  - [Command-Line Interface](#command-line-interface)
- [Troubleshooting](#troubleshooting)
- [Community Examples](#community-examples)

## Installation

### Prerequisites

Before you begin installation, ensure you have the following:

* **Python 3.12+** - The agent requires Python 3.12 or newer
* **Okta tenant with admin access** - You'll need superadmin privileges to generate an API token
* **Access to an AI provider** - You'll need at least one of the following:
  * Google Vertex AI 
  * OpenAI 
  * Azure OpenAI 
  * Local Ollama 
  * OpenAI-compatible providers (Fireworks AI, openrouter ..etc)

### Option 1: Standard Installation

If you prefer to run the application directly on your system:

#### 1. Clone the Repository
```bash
git clone https://github.com/fctr-id/okta-ai-agent
cd okta-ai-agent
```

#### 2. Set Up Python Virtual Environment

**Windows**
```batch
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\activate

# Install requirements
pip install -r requirements.txt
```

**Linux/MacOS**
```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install requirements
pip install -r requirements.txt
```

#### 3. Configure Your Environment
```bash
cp .env.sample .env
```

Edit the `.env` file with your settings:
```ini
# 🔐 Okta Configuration
OKTA_CLIENT_ORGURL=https://your-dev-instance.okta.com
OKTA_API_TOKEN=your-okta-api-token

# 🧠 AI Settings
AI_PROVIDER=vertex_ai
USE_PRE_REASONING=True

# 🌐 Vertex AI Configuration
VERTEX_AI_SERVICE_ACCOUNT_FILE=path/to/service-account.json
VERTEX_AI_REASONING_MODEL=gemini-1.5-pro
VERTEX_AI_CODING_MODEL=gemini-1.5-pro
```

## 🚀 Execute BUILD for the frontend files

```bash
cd src/frontend
npm run build
```
## 🚀 Running the Agent

After installation and configuration, you can run the Okta AI Agent in two different ways:

### 🌐 Web Interface

The web interface provides a user-friendly way to interact with the agent through your browser.

```bash
# Navigate to the scripts directory
cd scripts

# Start the web server
python start_server.py
```

📱 **Access the web interface at: https://localhost:8001**

The web interface allows you to:
- Submit queries through an intuitive chat interface
- View results in formatted tables
- Export data to various formats
- Visualize Okta relationships

### 💻 Command-Line Interface

The CLI is perfect for quick queries and automation scripts.

```bash
# First, sync your Okta data
python Fetch_Okta_Data.py

# Then start the CLI agent
python Okta_AI_Agent.py
```

You'll see a prompt where you can type natural language queries about your Okta environment.

### Option 2: Docker Installation

If you prefer to run the application in Docker:

#### 1. Create Required Directories
```bash
mkdir -p okta-ai-agent/data okta-ai-agent/logs okta-ai-agent/certs
cd okta-ai-agent
```

#### 2. Create and Configure .env File
```bash
# Download the sample env file
curl -o .env.sample https://raw.githubusercontent.com/fctr-id/okta-ai-agent/main/.env.sample

# Create your own .env file
cp .env.sample .env
```

Edit the `.env` file with your settings.


#### 3. Run with Docker
```bash
docker run -d \
  --name okta-ai-agent \
  -p 8001:8001 \
  -v $(pwd)/.env:/app/.env \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/logs:/app/logs \
  -v $(pwd)/certs:/app/certs \
  fctr/okta-ai-agent:latest
```

#### 4. Access the Application
- **Web Interface:** https://localhost:8001
- **View Logs:** `docker logs -f okta-ai-agent`
- **Sync Data:** `docker exec okta-ai-agent python Fetch_Okta_Data.py`

## Troubleshooting

### Common Issues

#### Connection Errors
- Ensure your Okta API token is valid and has sufficient permissions
- Check your internet connection
- Verify the Okta URL is correct and accessible

#### AI Provider Issues
- Verify your API keys are correct and not expired
- Check if you have sufficient quota/credits with your AI provider
- For Ollama, ensure the service is running and models are properly loaded

#### Database Errors
- Check for file permission issues with the SQLite database
- Ensure you have sufficient disk space
- Try resetting the database if it becomes corrupted

### Logs

Check the logs for detailed error information:
- Log files are stored in the `logs` directory
- Default log level is INFO
- You can change log level in your `.env` file: `LOG_LEVEL=DEBUG`

## Community Examples

Try these example queries to get started:

* 👥 "Who are my active users?"
* 🎯 "Show me users in the 'Sales' application"
* 📱 "List everyone with PUSH authentication"
* 👤 "Find users without MFA"
* 🔑 "Show expired API tokens"
* 📊 "Count users by department"
* 🔍 "Find users with access to Salesforce and Workday"
* 🛑 "List deactivated users in the last 30 days"

Want to contribute your own examples? Visit our [Community Query Repository](https://messy-heath-9e9.notion.site/19cc111b8adc80718a40e59d1c41b30f?v=19cc111b8adc8013b94e000ce7e23638&pvs=4).
