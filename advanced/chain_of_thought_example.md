# Chain-of-Thought (Reasoning Scaffold)

## Why

Forcing the model to externalize intermediate reasoning before the final answer measurably improves accuracy on multi-step tasks. Each reasoning token becomes additional context the model conditions on for the next token.

The engineering move: **separate reasoning from output structurally** so your code can strip the scratch work and only parse the result.

## Prompt

```
You are SupportTriageBot. Classify the ticket below.

Step 1 — write your reasoning inside <thinking> tags.
Step 2 — write the final JSON inside <answer> tags.

Only the <answer> block will be consumed by downstream code.

<ticket>{{ticket_text}}</ticket>
```

## Example output

```xml
<thinking>
Customer mentions "charged twice" and "refund" → billing issue.
No mention of broken product or shipping.
Tone is frustrated and they used caps → urgency: high.
Summary should capture double-charge and refund request.
</thinking>
<answer>{"category": "billing", "urgency": "high", "summary": "Customer was charged twice for their subscription and is requesting a refund."}</answer>
```

## Parsing in code

```python
import re, json

def parse_cot_response(text: str) -> dict:
    match = re.search(r"<answer>(.*?)</answer>", text, re.DOTALL)
    if not match:
        raise ValueError("No <answer> block found")
    return json.loads(match.group(1).strip())
```

## When to use

- Multi-step classification with overlapping criteria
- Any task where "show your work" would catch errors a direct answer misses
- High-stakes outputs (refunds, escalations, routing to humans)

## Token cost trade-off

Reasoning tokens cost money. Reserve CoT for tasks where accuracy gain justifies the overhead. For simple single-label classification, skip it.
