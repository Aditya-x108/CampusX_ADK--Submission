# Video 2 · Library Help Desk Bot | Solution and explanations

**For the instructor.** Share only `Assignment.md` with students. The code was run on google-adk 2.17.1 and litellm 1.106.2 against local stand-in model servers, so real model replies were not tested.

## Task 1 solution

### `library_bot/agent.py`

```python
import os

from google.adk.agents.llm_agent import Agent
from google.adk.models.lite_llm import LiteLlm
from google.genai import types

# One line in .env chooses the model, so this file never changes.
#   BOT_MODEL=gemini-3.5-flash          Gemini, called directly by ADK
#   BOT_MODEL=groq/openai/gpt-oss-20b   another provider, called through LiteLLM
MODEL_NAME = os.getenv("BOT_MODEL", "gemini-3.5-flash")

# A "/" means "provider/model", which is the LiteLLM naming style.
model = LiteLlm(model=MODEL_NAME) if "/" in MODEL_NAME else MODEL_NAME

FACTS = """
- Open Tuesday to Sunday, 9 AM to 8 PM. Closed on Monday.
- A member can have at most 4 books at a time.
- The loan period is 14 days.
- A book can be renewed once, for 7 days, only if no other member has reserved it.
- The late fine is Rs 3 per book per day.
- For a lost book, the member pays the replacement price plus a Rs 50 processing fee.
- Study rooms are booked at the front desk, for at most 2 hours.
"""

INSTRUCTION = f"""You are the help desk assistant of Riverside Public Library.

Rules:
1. For library questions, use only the facts below. Never guess or add a rule.
2. If the facts do not answer a question, say that you do not know and ask the
   member to speak to the librarian at the front desk.
3. You cannot renew, reserve or book anything. Never say that you did it.
   Explain the matching rule and send the member to the front desk.
4. Remember what the member tells you during the conversation.
5. Answer in plain text, in at most 3 sentences.

Facts:
{FACTS}"""

root_agent = Agent(
    model=model,
    name="library_desk_bot",
    description=(
        "Answers members' questions about Riverside Public Library: opening "
        "hours, borrowing limits, renewals, fines and study rooms."
    ),
    instruction=INSTRUCTION,
    generate_content_config=types.GenerateContentConfig(
         temperature=0.2,
         max_output_tokens=1024,
    ),
)
```

### `library_bot/.env.example`

```dotenv
GOOGLE_GENAI_USE_ENTERPRISE=0
GOOGLE_API_KEY=paste-your-google-ai-studio-key
BOT_MODEL=gemini-3.5-flash
# To switch provider, change BOT_MODEL and add that provider's key:
# BOT_MODEL=groq/openai/gpt-oss-20b
# GROQ_API_KEY=paste-your-groq-key
```

### `requirements.txt`

```text
google-adk==2.17.1
litellm==1.106.2
```

### The four files

| File | Purpose |
| --- | --- |
| `__init__.py` | Makes the folder a Python package and imports agent |
| `agent.py` | Defines root_agent, the entry point ADK looks for |
| `.env` | Holds keys and settings, outside the code |
| `.gitignore` | Keeps .env and .adk/ (local session data) out of Git |

### Why the code works

**Model.** A plain string is enough for Gemini. For other providers, LiteLlm translates ADK’s request. In `groq/openai/gpt-oss-20b`, groq is the provider and the rest is the model.

**Switching.** ADK loads `.env` before it imports `agent.py`, so `os.getenv` sees `BOT_MODEL`. A variable already set in your terminal wins over `.env`.

**Name.** It must be a valid Python identifier. It appears as the author of the bot’s events.

**Description and `instruction`.** Other agents read `description` to decide whether to hand over a task. `instruction` tells this agent how to behave. ADK also adds the `description` to this agent’s own system prompt.

**Configuration.** `temperature` and `max_output_tokens` sit inside `generate_content_config`. ADK passes both to Gemini and, through LiteLLM, to the second provider.

**Braces.** ADK reads `{word}` in an `instruction` as a state variable. The f-string fills `{FACTS}` first, so none is left.

## Task 2 solution

| Part | Commands | What a student should see |
| --- | --- | --- |
| A | `adk run library_bot` | Monday: closed. Wi-Fi: does not know, see the librarian |
| B | `adk web` | Session 1 remembers Asha. Session 2 does not know the name |
| C | `adk api_server --port 8001` | `GET /list-apps` returns `["library_bot"]` |
| D | Edit `BOT_MODEL`, restart `adk web` | The event’s model is `openai/gpt-oss-20b` for the Groq example |
| E | `max_output_tokens=16` | An empty or cut-off reply, with `MAX_TOKENS` in the event |

**Events.** The author of a bot reply is `library_desk_bot`. The author of your message is user. Token counts are in the usage metadata, and the call time is in the trace. Numbers differ for each student.

**Ports.** Both servers use port 8000 by default. Without `--port`, the second one fails with address already in use.

**Token limit.** The model did not break. On Gemini 3 models, the limit covers thinking tokens as well as the visible answer. With 16 tokens, little or nothing is left for the answer. Raise the limit.

### Model answers to the questions

1. Conversation history belongs to a session. ADK sends that history with each new message. A new session starts with an empty history, so the name is not there.
2. The bot has no tools, so it can only write text. To act as an agent it needs tools, such as a function that renews a book in the library system.
3. `description`. Another agent reads it to choose who gets a task. `instruction` controls how your agent behaves once it has the task.
4. A 503 means the model service is unavailable or overloaded, which is common on the free tier. Wait and retry, or switch `BOT_MODEL` to the second provider. The code is not the cause.

## Task 3 solution

The bugs appear in this order.

| Bug | Error or symptom | Cause | Fix |
| --- | --- | --- | --- |
| 1 | `max_output_token` ... Extra inputs are not permitted | Misspelled setting | `max_output_tokens` |
| 2 | `temperature` is a `GenerateContentConfig` field | Passed to `Agent` directly | Move it into `generate_content_config` |
| 3 | Must be a valid Python identifier | Spaces in name | `gym_front_desk` |
| 4 | No root_agent found for 'gym_bot' | Variable is called `gym_agent` | Rename it to `root_agent` |
| 5 | No error, but Gemini still answers | Code reads `MODEL`, while `.env` sets `BOT_MODEL` | `os.getenv("BOT_MODEL", ...)` |

**How to prove bug 5.** Before the fix, the event shows `gemini-3.5-flash` as the model, although `.env` names another provider. After the fix, it shows the second provider’s model. Asking the bot which model it is proves nothing, because a model can answer that wrongly. Renaming the variable in `.env` to `MODEL` also works, but one name for both bots is better.

**The lesson.** Bugs 1 to 4 fail loudly. Bug 5 is harder, because a default value hides the mistake. Check which model answered, not only that an answer came.

### Fixed `gym_bot/agent.py`

```python
import os

from google.adk.agents.llm_agent import Agent
from google.adk.models.lite_llm import LiteLlm
from google.genai import types

MODEL_NAME = os.getenv("BOT_MODEL", "gemini-3.5-flash")
model = LiteLlm(model=MODEL_NAME) if "/" in MODEL_NAME else MODEL_NAME

root_agent = Agent(
    model=model,
    name="gym_front_desk",
    description="Answers questions about PowerHouse Gym.",
    instruction=(
        "You are the front desk of PowerHouse Gym. The gym is open 6 AM to "
        "10 PM every day. A monthly pass costs Rs 1200."
    ),
    generate_content_config=types.GenerateContentConfig(
        temperature=0.2,
        max_output_tokens=1024,
     ),
)
```

## Notes for the instructor

### Coverage of Video 2

| Concept in the video | Tested in |
| --- | --- |
| Virtual environment, install, version check | Task 1 |
| adk create and the project files | Tasks 1 and 3 |
| Model, name, description, instruction, root agent | Tasks 1 and 3 |
| adk run , adk web , adk api_server | Task 2, A to C |
| Sessions, short-term memory, events, traces | Task 2, B and F |
| LiteLLM and provider switching | Tasks 1 to 3 |
| Temperature and maximum output tokens | Tasks 1, 2E and 3 |
| 503 errors, chatbot versus agent | Task 2, F |

State, artifacts and evaluation sets are only previewed in the video, so they are not assessed.

### Where the video is out of date (checked 26 December 2026)

**Temperature.** The video sets it for Gemini 3.5 Flash. Google’s guide now says to remove sampling settings for Gemini 3 models. Some newer Gemini models ignore them, and later ones will reject them. If that reaches your model, remove `temperature` from the assignment.

**GPT-4o.** The video switches to it. OpenAI shuts it down on 14 January 2027, so the assignment does not use it. Its listed replacement, gpt-6-luna, rejected `temperature=0.2` in LiteLLM 1.106.2.

**LiteLLM installation.** Versions 1.82.7 and 1.82.8 contained malicious code. The assignment pins a tested version instead of installing whatever is latest.

**Windows.** If LiteLLM raises `UnicodeDecodeError`, set the environment variable `PYTHONUTF8=1`.
