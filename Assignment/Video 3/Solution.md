# Video 3 · Workshop Prep Assistant | Solution

A workshop code means something inside the club. The public search engine needs a topic. The key decision is to look up that topic locally and send it to Tavily only when a resource is requested.

## Setup in VS Code

Open a working folder in VS Code and use a PowerShell terminal. If your ADK environment is already active, skip the first two commands.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install google-adk==2.17.1 langchain-tavily==0.2.18
```

Create a folder named `workshop_agent` and put these three files inside it. Keep `.env` private and add it to your local `.gitignore`.

**1. `workshop_agent/.env`** — fill in both values locally.

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=FALSE
GOOGLE_API_KEY=
TAVILY_API_KEY=
```

**2. `workshop_agent/__init__.py`**

```python
from . import agent
```

**3. `workshop_agent/agent.py`**

```python
from google.adk.agents import Agent
from google.adk.tools.langchain_tool import LangchainTool
from langchain_tavily import TavilySearch

WORKSHOPS = {
    "W01": {"title": "Data Cleanup", "room": "Lab A", "topic": "pandas dropna"},
    "W02": {"title": "First Chart", "room": "Lab B", "topic": "Matplotlib bar chart"},
    "W03": {"title": "Undo a Change", "room": "Lab C", "topic": "Git revert"},
}


def list_workshops() -> dict:
    """List the club workshops when the user wants to see their options.

    Returns:
        A status and a list of workshop codes and titles.
    """
    items = [{"code": code, "title": row["title"]}
             for code, row in WORKSHOPS.items()]
    return {"status": "success", "workshops": items}


def get_workshop(code: str) -> dict:
    """Look up the room and preparation topic for one workshop.

    Args:
        code: Workshop code from the club catalogue, for example W01.

    Returns:
        A status with workshop details or a message for an unknown code.
    """
    code = code.strip().upper()
    if code not in WORKSHOPS:
        return {"status": "not_found", "message": "Please check the workshop code."}
    return {"status": "success", "code": code, **WORKSHOPS[code]}


search = TavilySearch(max_results=3, topic="general")
tavily_tool = LangchainTool(tool=search)

root_agent = Agent(
    name="workshop_agent",
    model="gemini-3.5-flash",
    description="Helps club members find workshops and preparation resources.",
    instruction="""
    Use list_workshops for the catalogue. For a specific workshop, call
    get_workshop with its code. If the code is missing, ask for it first.
    Only local tools establish club facts. Never search the web for a room.
    If the code is unknown, ask for a corrected code and stop.
    Only when the student asks for a learning resource and lookup succeeds,
    use Tavily to search for the returned topic plus 'official documentation'.
    Do not include internal codes, room names or personal data in the search.
    Give the workshop title and room. For a resource request, add one relevant
    URL from the results and a sentence explaining its relevance. Prefer
    official documentation. If search fails or has no relevant link, keep
    the local facts and say you could not verify a link. Never invent a URL.
    """,
    tools=[list_workshops, get_workshop, tavily_tool],
)
```

The model name follows the lecture. If it is unavailable to your account, select a function-calling model you can access and use the corresponding credentials. Run `adk web` from the parent of `workshop_agent`, open the displayed address and select the agent.

## How the agent solves the problem

The functions have different jobs. The list gives an undecided student the available choices. The lookup converts a known code into confirmed details. Its named fields allow the model to use the topic independently of the room. A failed lookup has no topic, so there is no valid search to make.

### How function calling works in ADK

When Python functions are registered as tools, ADK uses their names,
type annotations and docstrings to describe their capabilities to the
model.

1. The model examines the user's request and selects an appropriate tool.
2. It generates a function call with the required arguments.
3. ADK executes the corresponding function.
4. The tool returns its result, which ADK passes back to the model.
5. The model uses that result to generate a response or request another
   tool call.

Returning a descriptive dictionary helps the model distinguish between
successful execution and errors. For example, when a workshop code is
invalid, the agent should ask for a correction instead of performing an
unnecessary web search.

**Sample report for test 3.** The model asks ADK to run `get_workshop(code="W02")`. The result supplies “Matplotlib bar chart”, so the next call can search for “Matplotlib bar chart official documentation”. `LangchainTool` lets ADK expose and invoke the LangChain Tavily tool alongside the Python functions. ADK returns the search results to the model, which can now explain why one page is useful.

## Evaluate the behaviour

Use a new conversation for each message in the assignment. The following are expected calls, not a transcript of live API requests.

| Test | Calls to look for | What earns credit |
|---|---|---|
| 1 | `list_workshops()` | W01 Data Cleanup, W02 First Chart and W03 Undo a Change. No Tavily call. |
| 2 | `get_workshop("w01")` | Data Cleanup in Lab A. Normalising the code before the call is fine. |
| 3 | `get_workshop("W02")` → `tavily_search(query="Matplotlib bar chart official documentation")` | First Chart in Lab B. Check that the URL appears in the results and that it actually covers bar charts. No room or club code in the query. |
| 4 | `get_workshop("W99")` | No invented topic, room or search. Requests a correct code. |
| 5 | No calls | Asks which workshop code the student has. |

Search rankings, titles and wording may vary. Accept any relevant returned link with a clear explanation. If Tavily returns no useful result or reports a failure, the agent should still give the verified room and acknowledge the missing link. A failed search tests fallback behaviour. Repeat test 3 after restoring access to verify successful retrieval.

### Handling variations in tool execution

The exact sequence of tool calls may vary between model responses.
For example, the model may additionally call `list_workshops()` before
or alongside `get_workshop()`.

An additional catalogue lookup is acceptable if the correct workshop
is identified, the search query uses the retrieved topic and the final
response is supported by the tool results.

However, unnecessary repeated calls should be addressed by improving
tool descriptions and agent instructions. Searching for an invalid
workshop or inventing a resource URL should be treated as incorrect
behaviour.

## Acceptable alternatives

The local functions may live in a separate module. A dictionary keyed by workshop code is also acceptable for the listing. Status labels may differ if the agent can distinguish a successful lookup from a missing record. Both custom functions and a Tavily tool wrapped with `LangchainTool` are required.

## Common mistakes and feedback

| Observation | Feedback |
|---|---|
| The agent searches for “W02 Lab B”. | Inspect the first result. Specify that only its topic belongs in the query with “official documentation”. |
| The answer gives a plausible URL without a search. | Compare the reply with the actual tool results. Require a returned URL or an explicit limitation. |
| Room-only questions consume search calls. | Make a resource request a condition for using Tavily. |
| The agent searches after an unknown code. | Give failed lookups a distinct status and tell the agent to stop and request a correction. |
| The agent fails to load due to a missing Tavily key. | Check the filename is exactly `.env`, verify the key name and restart ADK Web. |
| ADK cannot use the third-party tool. | Check that the registered object is the result of `LangchainTool(tool=search)` and that both packages are installed in the active environment. |
