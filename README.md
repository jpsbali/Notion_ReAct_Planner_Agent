# Notion ReAct Planner Agent

This project implements a **ReAct (Reasoning and Acting) Agent** that integrates with **Notion** to help you manage your calendar and notes using natural language. Powered by **Groq's LLM** and **LangChain**, this agent can reason through your requests, interact with Notion databases, and check the weather.

## 🚀 Features

-   **Natural Language Interface**: Chat with your planner to manage tasks.
-   **Notion Calendar Integration**:
    -   View events for specific dates.
    -   Add new events to your Notion calendar.
-   **Notion Notes Integration**:
    -   Retrieve pending notes/tasks.
    -   Add new notes to your Notion database.
-   **Weather Updates**: Check the weather (via integrated tools).
-   **ReAct Logic**: The agent "thinks" before acting, deciding which tool to use based on your prompt.

## 🛠️ Prerequisites

-   **Python 3.12**
-   **Notion Account**: You need a Notion workspace.
-   **Groq API Key**: For the LLM inference.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yashprogrammer/ReAct_agent.git
cd ReAct_agent
```

### 2. Install Dependencies

This project recommends using [uv](https://github.com/astral-sh/uv) for faster dependency installation.

```bash
uv sync
```

Or using standard pip:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory:

```ini
GROQ_API_KEY="your_groq_api_key"
NOTION_API_KEY="your_notion_integration_token"
```

### 4. Setup Notion Integration

1.  Go to Notion My Integrations and create a new integration.
2.  Copy the **Internal Integration Secret** and paste it as `NOTION_API_KEY` in your `.env` file.
3.  Create a new Page in Notion (e.g., "My Planner").
4.  **Important**: Click the `...` menu on the top right of the page, go to **Connections**, and add your new integration.

### 5. Auto-Create Notion Databases

Run the setup script to automatically create the required Calendar and Notes databases inside your Notion page.

```bash
python scripts/setup_notion_databases.py
```

Follow the on-screen prompts. You will need to provide the **Page ID** (or URL) of the parent page you created in step 4.

Once finished, the script will output the `NOTION_CALENDAR_DB_ID` and `NOTION_NOTES_DB_ID`. **Add these to your `.env` file.**

Your `.env` should now look like this:

```ini
GROQ_API_KEY="gsk_..."
NOTION_API_KEY="secret_..."
NOTION_CALENDAR_DB_ID="32_char_id..."
NOTION_NOTES_DB_ID="32_char_id..."
GOOGLE_API_KEY="..."
```

## 🏃‍♂️ Running the Application

### Local Development

Start the FastAPI server:

```bash
python main.py
```

The server will start at `http://0.0.0.0:8000`.

Open your browser and navigate to:
👉 **http://localhost:8000**

### Using Docker

1.  **Build the image:**

    ```bash
    docker build -t react-agent .
    ```

2.  **Run the container:**

    ```bash
    docker run -d \
      --name react_agent_container \
      -p 8000:8000 \
      --env-file .env \
      react-agent
    ```

## 📂 Project Structure

```
.
├── agent/
│   └── bot.py               # Agent initialization and configuration
├── api/
│   └── server.py            # FastAPI endpoints
├── scripts/
│   └── setup_notion_databases.py # Helper script for Notion setup
├── static/                  # Frontend UI (HTML/JS/CSS)
├── tools/
│   ├── notion_calender.py   # Calendar tools
│   ├── notion_notes.py      # Notes tools
│   └── weather.py           # Weather tool
├── main.py                  # Entry point
└── .github/workflows/       # CI/CD configuration
```
