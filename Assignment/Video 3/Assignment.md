# Video 3 · Workshop Prep Assistant

**Google ADK tools** · Easy to moderate · 35–45 minutes after setup

A coding club runs three workshops. Its volunteers keep the room assignments locally, while students want up-to-date links to public documentation. Build one ADK agent that can answer both parts of a question like this one.

> I’m attending W02. Where should I go, and can you find me one page to read beforehand?

The student supplied only a workshop code. Your agent must find the correct topic before searching the web.

## 1. Use the club’s catalogue

Create a package named `workshop_agent` using the ADK setup from the lecture. Put `from . import agent` in `__init__.py`. Copy this fictional catalogue into `agent.py`.

```python
WORKSHOPS = {
    "W01": {"title": "Data Cleanup", "room": "Lab A", "topic": "pandas dropna"},
    "W02": {"title": "First Chart", "room": "Lab B", "topic": "Matplotlib bar chart"},
    "W03": {"title": "Undo a Change", "room": "Lab C", "topic": "Git revert"},
}
```

Use your existing function-calling model and local credentials. Install the lecture packages with `python -m pip install google-adk==2.17.1 langchain-tavily==0.2.18`. Set `TAVILY_API_KEY` in your local agent `.env` alongside your model settings.

## 2. Build and register three tools

| Tool | Your task |
|---|---|
| `list_workshops() -> dict` | Return a success status and the code and title of each workshop. |
| `get_workshop(code: str) -> dict` | Ignore outer spaces and letter case. Return a status, code, title, room and topic on success. For an unknown code, return a clear failure status and a helpful message. |
| Tavily Search | Create `TavilySearch` with a maximum of three results. Wrap it with ADK’s `LangchainTool`. |

Write descriptive docstrings for the Python functions. Register both functions and the wrapped search tool on a single `root_agent`. Let ADK execute the tools. No built-in search tool, database or custom runner is needed.

## 3. Decide when the agent should search

Write agent instructions that enforce the following behaviour.

- Use the catalogue for club information. Keep the directory data out of the agent instructions.
- For a specific workshop, ask for a missing code. If lookup fails, ask for a correction and stop.
- Only search when a student requests a learning resource for a valid workshop. Use the returned topic and the words “official documentation” as the search query. Keep room names and workshop codes local.
- Give the title and room for a successful lookup. For a resource request, add one relevant URL from the results and explain its relevance in one sentence. Prefer official documentation. If no relevant link is available, retain the confirmed workshop details and explain the limitation.

## 4. Check the actual tool calls

Run `adk web` from the parent of `workshop_agent`. Start a fresh conversation for each test. Inspect the calls and their arguments in ADK Web.

| Test | Student message | Expected behaviour |
|---|---|---|
| 1 | “Which workshops can I attend?” | Lists all three codes and titles without searching. |
| 2 | “Where is w01?” | Gives Data Cleanup, Lab A. No web search. |
| 3 | “I’m attending W02. Where should I go, and can you find me one page to read beforehand?” | Looks up W02, then searches for its topic. Gives First Chart, Lab B and a relevant result if available. |
| 4 | “Find me a preparation link for W99.” | Reports the unknown code and asks for a correction. No web search. |
| 5 | “Can you find a reading link for my workshop?” | Asks for the code before using either source. |

## Submit

Submit a ZIP containing your agent package and a short `report.md`. Exclude API keys, `.env`, environment folders and caches. Record your model, the observed tool calls and arguments, and the outcome for each test. For test 3, explain why the local lookup comes first and what the ADK wrapper does. Avoid including credentials in screenshots or reports.
