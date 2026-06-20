# ResearchMind 🔬 · AI Research Agent

ResearchMind is an advanced, multi-agent AI research system. It leverages specialized collaborative agents—searching, scraping, writing, and critiquing—to deliver a polished, structured research report on any topic in real-time.

Built with **LangChain**, **Google Gemini (Gemini 3.5 Flash)**, and **Streamlit**.

---

## 🚀 Features

- **🔍 Search Agent:** Gathers recent, reliable web search results on the topic using Tavily Search API.
- **📄 Reader Agent:** Selects the most relevant source URL and extracts/scrapes deep content from it.
- **✍️ Writer Chain:** Compiles research from the search and reader agents into a beautifully structured, factual Markdown report.
- **🧐 Critic Chain:** Critiques the report, giving a score and actionable points for improvement.
- **💻 Interactive Web UI:** A custom, premium Streamlit dashboard to watch the agent execution loop live and download the final report.
- **🐚 Command Line Interface:** Run the pipeline in headless mode directly from your terminal.

---

## 🛠️ Prerequisites

- **Python 3.10+**
- **Google Gemini API Key** (Get one for free at [Google AI Studio](https://aistudio.google.com/))
- **Tavily Search API Key** (Get one for free at [Tavily](https://tavily.com/))

---

## 📦 Installation & Setup

You can install the dependencies using standard Python tools or the fast **`uv`** package manager.

### 1. Initialize Virtual Environment & Install Dependencies

**Using `uv` (Recommended):**
```bash
# Create a virtual environment
uv venv

# Activate it
.venv\Scripts\activate      # On Windows
source .venv/bin/activate    # On macOS/Linux

# Install dependencies
uv pip install -r requirements.txt
```

**Using standard `pip`:**
```bash
python -m venv venv
venv\Scripts\activate      # On Windows
source venv/bin/activate   # On macOS/Linux

pip install -r requirements.txt
```

### 2. Configure Environment Variables
Create a file named `.env` in the root of the project and populate it with your API keys:

```env
TAVILY_API_KEY=your_tavily_api_key_here
GOOGLE_API_KEY=your_gemini_api_key_here
```

---

## 🏃 Running the Project

You can run the project in two different modes:

### Option A: Web Application (Streamlit)
To launch the interactive dashboard in your browser:

```bash
# If using uv
uv run streamlit run app.py

# Standard Python
streamlit run app.py
```
Open **[http://localhost:8501](http://localhost:8501)** in your browser.

### Option B: CLI Mode (Command Line)
To execute the pipeline directly in your terminal:

```bash
# If using uv
uv run python pipeline.py

# Standard Python
python pipeline.py
```

---

## 🌐 Free Deployment

### Streamlit Community Cloud (Easiest)
1. Push your code to a public/private GitHub repository (ensure `.env` and `.venv/` are ignored).
2. Log in to [share.streamlit.io](https://share.streamlit.io/).
3. Click **New app**, select your repository, branch, and set the entry file to `app.py`.
4. Click **Advanced settings**, and paste your keys into the **Secrets** section:
   ```toml
   TAVILY_API_KEY = "your_key"
   GOOGLE_API_KEY = "your_key"
   ```
5. Click **Deploy!**

### Render (Free Web Service)
1. Push your code to GitHub.
2. Sign up on [Render](https://render.com/) and create a new **Web Service**.
3. Select your repository and configure:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
4. Add your secrets (`TAVILY_API_KEY` and `GOOGLE_API_KEY`) under **Advanced > Environment Variables**.
5. Click **Create Web Service**.
