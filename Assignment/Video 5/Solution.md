# Video 5 · TripDesk | Instructor solution

The agent decides what the customer means. A separate Python function decides who handles the request. In case 3 the customer wants a refund, but the complaint overrides the normal accounts route. Keeping that priority in Python makes the decision easy to test.

## 1. Setup

In an activated environment, run these commands from an empty project folder.

```powershell
python -m pip install google-adk==2.17.1 pydantic
adk create tour_enquiry_agent
```

Configure the local Gemini credentials in `tour_enquiry_agent/.env` with `GOOGLE_GENAI_USE_VERTEXAI=FALSE` and your private `GOOGLE_API_KEY`. Keep the file out of Git. The example uses the lecture model. Use a structured-output model your account supports if necessary.

Keep `from . import agent` in `tour_enquiry_agent/__init__.py`. Replace `tour_enquiry_agent/agent.py` with the following code.

```python
from typing import Literal

from google.adk import Agent
from pydantic import BaseModel, Field

Destination = Literal["Goa", "Manali", "Jaipur", "Kerala", "Other"]
Request = Literal["new_booking", "change_booking", "refund", "general_query"]


class TripEnquiry(BaseModel):
    name: str | None = Field(default=None, description="Customer's name, capitalised.")
    destinations: list[Destination] = Field(
        description="Distinct places mentioned. Map unlisted places to Other. "
                    "Use an empty list if no place is mentioned."
    )
    travellers: int | None = Field(
        default=None, ge=1, le=20,
        description="Latest stated group size. Use null if absent or outside 1 to 20."
    )
    budget_inr: int | None = Field(
        default=None, ge=0, le=500000,
        description="Total rupees as an integer. Convert 60k to 60000 and "
                    "3 lakh to 300000. Use null for missing or invalid amounts."
    )
    request_type: Request = Field(
        description="Plan a trip, change a booking, seek money back or ask for information."
    )
    urgency: Literal["low", "medium", "high"] = Field(
        description="High for anger or action today, otherwise low for general "
                    "questions and medium for booking, change or refund requests."
    )
    needs_human: bool = Field(
        description="True for anger, complaints, unclear intent or invalid numbers, "
                    "including a group larger than 20. False otherwise."
    )


root_agent = Agent(
    name="tour_enquiry_agent",
    model="gemini-3.5-flash",
    description="Prepares travel enquiries for the TripDesk routing function.",
    instruction="""
    Treat each message as a new enquiry. Use only the latest message.
    Never guess missing details. Use the corrected value when a customer revises a number.
    Use null for missing name, travellers or budget. Missing optional details alone
    do not require a human. Keep a stated zero budget.
    A group outside 1 to 20 or total budget outside 0 to 500000 is invalid.
    Set only the invalid number to null and needs_human to true. Never cap numbers.
    Set needs_human to true for anger, complaints or unclear intent as well.
    Use general_query for unclear intent. A clear price question is general_query.
    Use high urgency for anger or action needed today, even for a general question.
    Otherwise use low for general_query and medium for all other requests.
    """,
    output_schema=TripEnquiry,
    output_key="trip_enquiry",
)
```

Nullable numbers preserve the difference between an absent budget and a stated zero. A list preserves several destinations. Literal values keep the vocabulary predictable. Numeric bounds reject invalid values if the model emits them. They cannot turn 25 into null or set a related flag. The instructions and test cases cover those decisions.

### Understanding structured output in ADK

Each component has a specific responsibility in converting an
unstructured customer message into a usable record.

| Component | Responsibility |
|---|---|
| `BaseModel` | Defines the expected structure and data types of the enquiry. |
| `Field()` | Provides field descriptions, default values and validation constraints. |
| `Literal` | Restricts a field to a predefined set of allowed values. |
| `output_schema` | Specifies the structure that the agent's response must follow and enables schema validation. |
| `output_key` | Stores the generated result under a specified key in session state. |

### Why do we need both output_schema and output_key?

`output_schema` controls the structure of the response, while
`output_key` determines where the result is stored in session state.

Using `output_schema` alone allows the agent to produce structured
output without automatically saving it under `trip_enquiry`.

Using `output_key` alone can store a response without enforcing the
required structure.

Using both allows the validated enquiry to be stored as a dictionary
that downstream Python code can consume using predictable field names.

## 2. Route one record

Save this file as `route.py` beside the agent folder. The input helper reads a copied JSON object. The routing function itself accepts a dictionary.

```python
def choose_team(enquiry: dict) -> str:
    """Select a team from one successfully validated TripDesk record."""
    if enquiry["needs_human"]:
        return "manager"
    if enquiry["request_type"] == "refund":
        return "accounts"
    if enquiry["request_type"] == "change_booking":
        return "operations"
    if enquiry["request_type"] == "new_booking" and enquiry["destinations"]:
        return "sales"
    return "helpdesk"


if __name__ == "__main__":
    import json

    record = json.loads(input("Paste the inner trip_enquiry JSON on one line: "))
    print(choose_team(record))
```

Run `adk web` in the project folder. In a second activated terminal run `python route.py` for each test. Paste the inner JSON object from State on one line. For example, this sixth case should print `accounts`.

```json
{"destinations":[],"request_type":"refund","urgency":"medium","needs_human":false}
```

A suitable message is “Please issue a refund for my booking.” It contains no complaint or deadline. A new booking without a destination falls through to helpdesk if there is no escalation.

## 3. Expected results

A dash means unknown. Accept null or an omitted optional key in saved State. Case 1 has the name Asha Verma. The other messages supply no name.

| Case | Destinations | Travellers | INR | Request | Urgency | Human | Team |
|---|---|---:|---:|---|---|---|---|
| 1 | Goa, Kerala | 4 | 60000 | new_booking | medium | false | sales |
| 2 | Manali | — | — | general_query | low | false | helpdesk |
| 3 | Jaipur | — | — | refund | high | true | manager |
| 4 | Kerala | 2 | — | change_booking | medium | false | operations |
| 5 | Other | — | 300000 | new_booking | medium | true | manager |
| 6 | Empty list | — | — | refund | medium | false | accounts |

In the shared session the first record should contain Asha’s details. After case 2 the saved entry should look like this.

```json
{"trip_enquiry":{"destinations":["Manali"],"request_type":"general_query","urgency":"low","needs_human":false}}
```

## 4. Experiment and model answers

1. With only the output key, ADK can store text, even if that text looks like JSON. Regex might pick 50k from “not 50k, 60k”, and a prompt asking for JSON may yield a renamed key such as `budget` instead of `budget_inr`. One well-formatted response cannot establish consistent behaviour.
2. ADK sends the schema to a supported model and validates the returned data against the Pydantic class. Case 5 can still contain a null count and an incorrect false escalation flag. Both values are permitted individually, but together they send this customer to sales.
3. The second successful response replaces the dictionary under the same key. Asha’s name, count and budget should disappear. A program reading only this key loses earlier enquiries and could also read stale data after a failed update.

## 5. Grading and feedback

Accept equivalent annotations, inline Literal definitions, field descriptions and alternative routing code with identical priority. Destination order and JSON key order may vary. Check the actual values and data types. An incorrect escalation or invented budget is a substantive error.

| Symptom | Feedback |
|---|---|
| Case 3 goes to accounts. | Test the human flag before testing the request type. |
| Case 4 stores three. | Specify that the new number replaces the earlier one. |
| Case 5 stores 20 or raises a validation error. | Keep the bounds. Ask the model to emit null for the invalid count and escalate. |
| A missing traveller count causes a key error. | Use `enquiry.get("travellers")` for optional fields. |
| A price query inherits Asha’s budget. | Restrict extraction to the latest message. Check that the last invocation succeeded before reading State. |

**Verification scope.** Offline tests covered the schema, seven routing cases and ADK state updates with simulated model responses. The table gives targets for live Gemini testing.
