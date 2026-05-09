**Project Overview**
- **Name:** ResearchMind — Multi-Agent AI Research Pipeline.
- **Purpose:** Coordinate specialized agents (search, reader/scraper, writer, critic) to produce a polished research report from a user-supplied topic.

**Features**
- **Multi-Agent Pipeline:** Orchestrates four steps: search, reader (scrape + extract), writer (draft), critic (review).
- **Streamlit UI:** Interactive front-end served by Streamlit via `app.py`.
- **Graceful Degradation:** When OpenAI quota or rate limits occur, the app preserves partial outputs and uses local fallback content so the user still gets useful output.
- **Retry on transient 429s:** Exponential backoff retries for rate-limit transient errors.

**Architecture**
- **Frontend:** [app.py](app.py) — Streamlit app that drives the pipeline and renders results.
- **Agents & Chains:** [agents.py](agents.py) — builds agent components (search, reader) and chains (writer, critic).
- **Pipeline helpers:** [pipeline.py](pipeline.py) and [tools.py](tools.py) contain shared utilities and helper functions.
- **Dependencies:** [requirements.txt](requirements.txt)

**Key Files**
- **[app.py](app.py):** Main Streamlit application and orchestration logic.
- **[agents.py](agents.py):** Agent and chain constructors that encapsulate LLM and tool usage.
- **[pipeline.py](pipeline.py):** Higher-level pipeline utilities and glue logic.
- **[tools.py](tools.py):** Third-party and local tools used by agents.
- **[requirements.txt](requirements.txt):** Python dependencies used by the project.
- **[.env](.env):** Local environment variables (API keys). *Do not commit real secrets to VCS.*

**Setup (local)**
- Create and activate a Python virtual environment in the project root.

```bash
python -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
```

- Install dependencies:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

- Add environment variables (recommended via OS env or .env). Minimum required:
  - `OPENAI_API_KEY` — OpenAI API key with sufficient quota.
  - `TAVILY_API_KEY` — (optional) API key used by some scraping tools.

**Run**
- Start the Streamlit app:

```bash
.venv/bin/streamlit run app.py
```

- Open your browser at `http://localhost:8501`.

**Behavior under OpenAI errors**
- If the OpenAI API returns `insufficient_quota` or similar billing errors the app will:
  - Show a clear message in the UI linking to OpenAI error docs.
  - Preserve any partial step outputs (search/reader) collected so far.
  - Fill missing outputs with local fallback text so a complete report view is still available.
- For transient rate-limit (429) responses the app applies exponential-backoff retries before surfacing an error.

**Security & Best Practices**
- **Do not commit API keys.** Remove `.env` from source control and keep secrets in OS environment variables or a secrets manager.
- **Throttle requests.** Avoid rapid repeated submissions which may trigger rate limits.
- **Monitor usage.** Check OpenAI dashboard for quota and billing details.

**Development notes**
- To debug agent behaviour, add logging inside `agents.py` and `pipeline.py` or run the app in a terminal to view Streamlit logs.
- The UI uses `st.session_state` to track progress and results. The app intentionally preserves partial results on failures so you can iterate without losing work.

**Next steps / Enhancements**
- Integrate a local open-source model as a fallback when OpenAI is unavailable.
- Add caching for previous queries to reduce API usage.
- Expand tests around agent chaining and failure modes.

**Contact / Contributing**
- Open issues or PRs against this repository. Provide reproducible steps and sample inputs when filing bugs.

---


This README is a concise guide to run and understand the ResearchMind project. If you want, I can (a) add a richer offline fallback using cached real responses, (b) remove the `OPENAI_API_KEY` from `.env` and guide on secure configuration, or (c) add an automated health-check that warns when quota is low.
