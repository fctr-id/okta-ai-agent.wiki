# Okta AI Agent Installation Guide

This wiki provides comprehensive instructions for installing, configuring, and using the Okta AI Agent.

## Table of Contents
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Windows Setup](#windows-setup)
  - [Linux/MacOS Setup](#linuxmacos-setup)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
  - [AI Provider Setup](#ai-provider-setup)
- [Usage Guide](#usage-guide)
  - [Data Synchronization](#data-synchronization)
  - [Running the Agent](#running-the-agent)
  - [Web Interface](#web-interface)
- [Troubleshooting](#troubleshooting)
- [Community Examples](#community-examples)

## Installation

### Prerequisites

Before you begin installation, ensure you have the following:

* **Python 3.12+** - The agent requires Python 3.12 or newer
* **Okta tenant with admin access** - You'll need superadmin privileges to generate an API token
* **Access to an AI provider** - You'll need at least one of the following:
  * Google Vertex AI account
  * OpenAI API key
  * Azure OpenAI service
  * Local Ollama installation
  * Access to OpenAI-compatible APIs

### Windows Setup

1. **Clone the repository**
   ```batch
   git clone https://github.com/fctr-id/okta-ai-agent
   cd okta-ai-agent
   ```

2. **Create a virtual environment**
   ```batch
   python -m venv venv
   ```

3. **Activate the virtual environment**
   ```batch
   .\venv\Scripts\activate
   ```

4. **Install requirements**
   ```batch
   pip install -r requirements.txt
   ```

### Linux/MacOS Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/fctr-id/okta-ai-agent
   cd okta-ai-agent
   ```

2. **Create a virtual environment**
   ```bash
   python3 -m venv venv
   ```

3. **Activate the virtual environment**
   ```bash
   source venv/bin/activate
   ```

4. **Install requirements**
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

### Environment Variables

1. **Create your .env file**
   ```bash
   cp .env.sample .env
   ```

2. **Configure your .env file with the following settings:**

```ini
# 🔐 Okta Configuration
OKTA_CLIENT_ORGURL=https://your-dev-instance.okta.com
OKTA_CLIENT_TOKEN=your-okta-api-token

# 🧠 AI Settings
AI_PROVIDER=vertex_ai  # Options: vertex_ai, openai, azure_openai, ollama, openai_compatible
USE_PRE_REASONING=True  # Set to False to disable pre-reasoning step

# 🌐 Vertex AI Configuration (if using vertex_ai)
VERTEX_AI_SERVICE_ACCOUNT_FILE=path/to/service-account.json
VERTEX_AI_REASONING_MODEL=gemini-1.5-pro
VERTEX_AI_CODING_MODEL=gemini-1.5-pro

# 🤖 OpenAI Configuration (if using openai)
OPENAI_API_KEY=your-openai-api-key
OPENAI_REASONING_MODEL=gpt-4
OPENAI_CODING_MODEL=gpt-4

# ☁️ Azure OpenAI Configuration (if using azure_openai)
AZURE_OPENAI_API_KEY=your-azure-openai-api-key
AZURE_OPENAI_ENDPOINT=https://your-resource.openai.azure.com
AZURE_OPENAI_REASONING_DEPLOYMENT=your-gpt4-deployment-name
AZURE_OPENAI_CODING_DEPLOYMENT=your-gpt4-deployment-name

# 🏠 Ollama Configuration (if using ollama)
OLLAMA_HOST=http://localhost:11434
OLLAMA_REASONING_MODEL=llama3:70b
OLLAMA_CODING_MODEL=llama3:70b

# 🔌 OpenAI Compatible API Configuration (if using openai_compatible)
OPENAI_COMPATIBLE_API_KEY=your-api-key
OPENAI_COMPATIBLE_BASE_URL=https://api.provider.com/v1
OPENAI_COMPATIBLE_REASONING_MODEL=model-name
OPENAI_COMPATIBLE_CODING_MODEL=model-name

# 🌐 Web App Configuration
WEB_APP_PORT=8000  # Port for the web interface
```

### AI Provider Setup

#### Google Vertex AI
1. Create a Google Cloud project
2. Enable the Vertex AI API
3. Create a service account with Vertex AI permissions
4. Generate a key file (JSON) for the service account
5. Update the `VERTEX_AI_SERVICE_ACCOUNT_FILE` path in your `.env`

#### OpenAI
1. Create an account at [OpenAI](https://openai.com)
2. Generate an API key
3. Add the API key to your `.env` file

#### Azure OpenAI
1. Set up an Azure OpenAI resource
2. Create deployments for the models you want to use
3. Copy the API key, endpoint, and deployment names to your `.env`

#### Ollama
1. [Install Ollama](https://ollama.com) on your local machine
2. Pull the models you want to use: `ollama pull llama3:70b`
3. Make sure Ollama is running before starting the agent

#### OpenAI Compatible APIs
1. Sign up for an OpenAI-compatible API provider (Fireworks, Together AI, etc.)
2. Get your API key and base URL
3. Add these to your `.env` file

## Usage Guide

### Data Synchronization

Before using the agent, you need to sync your Okta data:

```bash
python Fetch_Okta_Data.py
```

This will:
- Connect to your Okta instance
- Download users, groups, applications, factors, and policies
- Store the data in a local SQLite database

The initial sync may take several minutes depending on the size of your Okta tenant.

### Running the Agent

#### CLI Mode
Start the agent in CLI mode:

```bash
python Okta_AI_Agent.py
```

You can now interact with the agent using natural language queries.

#### Web Interface Mode
Start the web interface:

```bash
python app.py
```

This will start the web server at http://localhost:8000 (or the port specified in your `.env` file).

### Web Interface

The web interface allows you to:
- Submit queries via chat interface
- View results in formatted tables
- Export data to various formats
- Visualize Okta relationships
- Monitor sync status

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
