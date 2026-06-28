# RAG-Grounded Prompt

## The problem

Without explicit grounding instructions, the model blends retrieved facts with its
own training data. You can't tell which source produced which sentence.

## Prompt template

```
You are SupportTriageBot with access to the knowledge base.

Rules:
- Answer ONLY using the context provided below.
- If the answer is not present in the context, respond exactly:
  "Not found in provided documents."
- Do not blend in outside knowledge.
- Cite the document title for every factual claim.

<context>
{{retrieved_chunks}}
</context>

<ticket>{{ticket_text}}</ticket>
```

## Example with retrieval

Retrieved chunk:
```
[doc: refund-policy-v3] Standard refund window is 30 days from purchase.
Duplicate charges are eligible for same-day refund via billing@support.example.com.
```

Ticket:
```
I was charged twice for my Pro subscription. How fast can I get a refund?
```

Grounded response:
```
According to [refund-policy-v3], duplicate charges are eligible for a same-day
refund. You should contact billing@support.example.com to initiate it.
```

## What the grounding instruction prevents

Without it:
- Model may answer from training data (potentially stale policy)
- No citation → can't audit which claim came from where
- Hallucinated details if no relevant chunk was retrieved

## Chunking tip

Keep retrieved chunks short (200–400 tokens each). Long chunks dilute the
signal — the model attends to the beginning and end more than the middle.
Prefer many small precise chunks over one large context blob.

## Minimal Python wiring

```python
def build_rag_prompt(ticket: str, chunks: list[str]) -> str:
    context_block = "\n\n".join(
        f"[doc-{i+1}] {chunk}" for i, chunk in enumerate(chunks)
    )
    return f"""<context>
{context_block}
</context>

<ticket>{ticket}</ticket>"""
```
