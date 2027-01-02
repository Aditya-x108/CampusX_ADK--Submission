# Video 5 · TripDesk
## Build a structured travel enquiry and routing agent

**Google ADK and Pydantic** · Moderate · 35–50 minutes with an existing ADK setup

A travel company receives messages about prices, new trips, booking changes and refunds. An angry refund request must reach a manager, while a routine refund goes to accounts. The same word, “refund”, appears in both. How can a Python program reliably tell them apart?

Build one ADK agent to interpret a message and one Python function to select the team. The agent supplies facts and classifications. The function applies the company’s routing policy.

### 1. Design the record

In your existing ADK environment, create a project folder and run `adk create tour_enquiry_agent` inside it. Use the Gemini setup from the lecture or another available model that supports structured output. In `tour_enquiry_agent/agent.py`, design a Pydantic class. Choose appropriate field types, allowed values, defaults and constraints. Describe each field.

| Field | Business rule |
|---|---|
| `name` | Capitalise the customer’s stated name. Leave it null if absent. |
| `destinations` | Collect distinct destinations using Goa, Manali, Jaipur, Kerala or Other. Map unlisted places to Other. Use an empty list if none are mentioned. |
| `travellers` | Use the corrected party size if the customer revises it. Valid whole numbers range from 1 to 20 inclusive. |
| `budget_inr` | Store total rupees as a whole number from 0 to 500000 inclusive. Interpret “60k” as 60000 and “3 lakh” as 300000. |
| `request_type` | Use `new_booking` for planning a trip, `change_booking` for altering an existing one, `refund` for money back and `general_query` for information or unclear intent. |
| `urgency` | Anger or action required today takes priority and means `high`. Otherwise general queries are `low` and all other requests are `medium`. |
| `needs_human` | True for anger, complaints, unclear intent or a stated number outside its valid range. Otherwise false. |

Missing numbers and invalid numbers both become null. **Only invalid numbers trigger escalation on their own.** Keep other valid details. Never reduce an excessive value to the maximum.

### 2. Connect and test the agent

Attach your class through `output_schema`. Save the result under `trip_enquiry` using `output_key`. Treat each message as an independent enquiry. Avoid regex, prompt-only JSON formatting, tools and additional agents.

Run `adk web` from the project folder. Send each message in a fresh session. Inspect the reply and the State tab. Record the saved dictionary and your routing result for each case.

| Case | Customer message | What to check |
|---|---|---|
| 1 | Hi, I am Asha Verma. 4 of us want to go to Goa and Kerala in January. Total budget is 60k. | Both destinations and the total budget survive. |
| 2 | how much is a manali trip? | The agent invents no amount or group size. |
| 3 | This is unacceptable! My Jaipur tour was cancelled and I still have not got my money back. I need it today. | Urgency and escalation affect the outcome. |
| 4 | Please move my Kerala trip to next month. We are now 2 people instead of 3. | Only the corrected count is used. |
| 5 | We are 25 college friends and want to plan a Ladakh trip. Our budget is 3 lakh. | Handle an unlisted place and an oversized group together. |

Now send **1 followed by 2 in the same fresh session**. Save the State view after each turn. Optional null values may be absent from State. Check whether Asha’s details remain in the second record.

### 3. Route the saved data

In `route.py`, write `choose_team(enquiry: dict) -> str`. Apply the first matching rule.

1. Human intervention required → `manager`.
2. Refund → `accounts`.
3. Change to an existing booking → `operations`.
4. New booking with at least one destination → `sales`.
5. Otherwise → `helpdesk`.

Use the inner dictionary saved under `trip_enquiry`. Copy it manually from State. If writing a Python dictionary, change JSON true, false and null to Python True, False and None. Test all five records and add one of your own that reaches accounts. The function must use no model calls or text parsing.

### 4. Experiment and explain

Temporarily remove only `output_schema`. Keep `output_key`, restart ADK Web and repeat case 1 in a fresh session. Record what was stored and restore the schema afterwards.

Answer each question in two or three sentences.

1. What changed in the experiment? Give one example each of how regex and a prompt asking for JSON can fail.
2. What does ADK do with the schema before and after generation? Why can a record with a valid shape still route case 5 incorrectly?
3. What did the second message replace in the shared session? Why would it be risky to use this key as a history of all customers?

### Submit

Upload `video5_yourname.zip` to the mentor’s submission link. Include your agent package with `__init__.py` and `agent.py`, plus `route.py` and `answers.md`. In the report include your model, six test records and teams, two same-session State screenshots, experiment observation and three answers. Exclude credentials, `.env`, virtual environments and caches.
