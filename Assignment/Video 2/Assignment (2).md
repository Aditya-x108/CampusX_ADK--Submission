# ADK Video 2 Assignment: Library Help Desk Bot

26 Dec 2026 · Aditya

## Overview

Build a help desk chatbot for a public library with Google ADK. Run it in three ways, switch its model provider, then fix a second, broken bot.

- Time: 2 to 3 hours.
- You will practise: project setup, `adk create`, the four agent settings, `adk run`, `adk web`, `adk api_server`, sessions and events, LiteLLM and model configuration.

## Inputs

### What you need

- Python 3.11 or newer (ADK 2.x does not run on older versions) and a code editor.
- A Google AI Studio API key.
- A second model provider. Use a free Groq key, Ollama on your own computer, or any LiteLLM provider that accepts `temperature=0.2`.

### Library fact sheet (your bot’s only source of library information)

- Open Tuesday to Sunday, 9 AM to 8 PM. Closed on Monday.
- A member can have at most 4 books at a time.
- The loan period is 14 days.
- A book can be renewed once, for 7 days, only if no other member has reserved it.
- The late fine is Rs 3 per book per day.
- For a lost book, the member pays the replacement price plus a Rs 50 processing fee.
- Study rooms are booked at the front desk, for at most 2 hours.

### Test messages

| No. | Message to send |
| --- | --- |
| Q1 | Are you open on Monday? |
| Q2 | I have one book that is 6 days late. What do I owe? |
| Q3 | I have two books, each 4 days late. What is the total fine? |
| Q4 | Please renew my book for me. |
| Q5 | What is the Wi-Fi password? |
| Q6 | My name is Asha and I already have 3 books. How many more can I take? Then, as a second message: What is my name? |

## Task 1: Build the library bot

1. Create a folder named `adk-video2-yourname` and open it in your editor. All commands below run from this folder.
2. Create and activate a virtual environment:

```bash
python3 -m venv venv               # Windows: python -m venv venv
source venv/bin/activate           # Windows PowerShell: venv\Scripts\Activate.ps1
```

3. Install the tested versions, then check that ADK reports version 2:

```bash
pip install "google-adk==2.17.1" "litellm==1.106.2"
adk --version
```

4. Run `adk create library_bot`. Choose `gemini-3.5-flash` and Google AI, then paste your key. In `REPORT.md`, say in one line what each of the four generated files does.
5. Edit `library_bot/agent.py` and set:
   - `name`: `library_desk_bot`
   - `description`: one sentence that says what this bot can help with
   - `instruction`: the fact sheet, plus your own rules that produce the behaviour under Expected outcome
   - `generate_content_config`: `temperature=0.2` and `max_output_tokens=1024`
6. In the same file, read an environment variable named `BOT_MODEL` and choose the model from it:

| Value of `BOT_MODEL` | Your code must |
| --- | --- |
| Not set | Use `gemini-3.5-flash` |
| No `/`, for example `gemini-3.5-flash` | Pass the name to the agent directly |
| Has `/`, for example `groq/openai/gpt-oss-20b` | Wrap the name in `LiteLlm` |

7. Add your second provider’s key to `library_bot/.env`, but keep `BOT_MODEL` on Gemini until Task 2 D. The Groq key name is `GROQ_API_KEY`. Ollama needs no key: set `OLLAMA_API_BASE=http://localhost:11434` and later use `ollama_chat/<model-name>` as the model name.

> **Note.** Google no longer recommends `temperature` for Gemini 3 models, so do not expect it to change Gemini’s answers. Set it anyway, as part of the configuration.

## Task 2: Run it and inspect it

Record your results in `REPORT.md`. Restart a running server after you edit `.env` or `agent.py`.

### A. Terminal

Run `adk run library_bot`. Send Q1 and Q5, then type exit.

### B. Web UI

Run `adk web` and open the URL it prints.

1. In a new session, send both Q6 messages.
2. Start another new session and send only: What is my name?
3. Open the event for one of the bot’s replies. Record its author, the model that answered, the input tokens, the output tokens and the time the model call took.

### C. API server

Keep `adk web` running. In a second terminal, activate the environment and start `adk api_server` so that both servers run together. Open `/docs` on the API server and use Try it out on `GET /list-apps`.

### D. Switch provider

Change only `.env` so that your second provider answers. Send Q2 in the web UI. Show from the event which model answered.

### E. Token limit

Set `max_output_tokens=16`, switch back to Gemini and send Q1. Describe the reply and the event, explain the cause, then restore 1024.

### F. Questions

Answer each in 2 or 3 sentences.

1. Why did the bot not know your name in the second session?
2. Why can the bot not renew a book? What would it need to become an agent?
3. A second agent for study room bookings is added later. Which setting of your agent helps another agent choose between them? How does it differ from `instruction`?
4. A classmate sees `503 UNAVAILABLE` from Gemini and starts rewriting `agent.py`. What should they do instead, and why?

## Task 3: Debug a gym bot

A teammate’s front desk bot has 5 bugs. Four stop it from starting. One raises no error.

1. Run `adk create gym_bot`.
2. Replace `gym_bot/agent.py` with the code below.
3. Copy `library_bot/.env` to `gym_bot/.env`, with `BOT_MODEL` set to your second provider.
4. Run `adk run gym_bot`. Fix one bug at a time, using the smallest change.

```python
import os

from google.adk.agents.llm_agent import Agent
from google.adk.models.lite_llm import LiteLlm
from google.genai import types

MODEL_NAME = os.getenv("MODEL", "gemini-3.5-flash")
model = LiteLlm(model=MODEL_NAME) if "/" in MODEL_NAME else MODEL_NAME

gym_agent = Agent(
     model=model,
     name="gym front desk",
     description="Answers questions about PowerHouse Gym.",
     instruction=(
         "You are the front desk of PowerHouse Gym. The gym is open 6 AM to "
         "10 PM every day. A monthly pass costs Rs 1200."
     ),
     temperature=0.2,
     generate_content_config=types.GenerateContentConfig(
         max_output_token=1024,
     ),
)
```

For each bug, write in `REPORT.md` the error message or symptom, the cause and your fix. For the silent bug, show how you proved that it was there and that it is fixed.

## Constraints and expected outcome

### Constraints

- One agent in each folder. Do not add tools, a database or other libraries.
- Changing the provider must need changes in `.env` only.
- Your bot answers in plain text, in at most 3 sentences.
- No API key may appear in anything you submit, including screenshots.

### Expected outcome

The exact wording changes from run to run. Only the behaviour is checked.

| No. | A correct reply |
| --- | --- |
| Q1 | Says the library is closed on Monday |
| Q2 | Gives Rs 18 |
| Q3 | Gives Rs 24 |
| Q4 | Says it cannot renew, gives the renewal rule, sends the member to the front desk |
| Q5 | Says it does not know and sends the member to the librarian |
| Q6 | Says 1 more book, then gives the name Asha |

The fixed gym bot starts without errors and your second provider answers it.

## Submission

Push your work to a public GitHub repository named `adk-video2-yourname` and submit its link. Use this structure:

```text
adk-video2-yourname/
├── library_bot/
│   ├── __init__.py
│   ├── agent.py
│   ├── .env.example
│   └── .gitignore
├── gym_bot/
│   ├── __init__.py
│   ├── agent.py               (fixed)
│   ├── .env.example
│   └── .gitignore
├── screenshots/
├── requirements.txt
├── REPORT.md
└── .gitignore                 (contains venv/ and __pycache__/)
```

- `.env.example` lists the variable names with placeholder values, never real keys.
- screenshots/ holds six images: `1-terminal.png`, `2-sessions.png`, `3-event.png`, `4-api-docs.png`, `5-second-provider.png` and `6-token-limit.png`.
- Before you push, run `git status` and check that no `.env` file and no `.adk/` folder is listed.
