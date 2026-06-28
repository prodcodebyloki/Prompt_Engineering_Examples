# Prompt Engineering for AI Engineers

> Prompts aren't requests. They're system components. This repo shows the difference.

Every example uses the same running agent — a **Customer Support Triage Agent** — so you see the same principle land across raw API calls, LangChain, and CrewAI without switching context.

---

## Mental model first

The LLM is a prediction machine. Given tokens so far → predict the next token → repeat.

Your prompt is the **only lever** on its output distribution:

```
Vague prompt   →  wide distribution   →  different answer every run
Tight prompt   →  narrow distribution →  near-identical structure every run
```

Same model. Same weights. Only the input changes. Every technique in this repo follows from that.

---

## Repo map

```
.
├── prompts/          # 5-step prompt evolution (Section 2)
├── schemas/          # Tool/function-calling JSON schema (Section 4)
├── examples/
│   ├── raw_api/      # Triage agent — Anthropic SDK
│   ├── langchain/    # Same agent — LangChain
│   └── crewai/       # Same agent — CrewAI
├── advanced/         # CoT, multi-agent, RAG, self-critique
├── security/         # Red-team prompts + mitigations checklist
└── assets/           # Thumbnail and visual assets
```

---

## The five prompt versions

Start here. Each file adds exactly one concept so the delta is obvious.

| File | What's added | Principle |
|------|-------------|-----------|
| `prompts/v1_vague.txt` | Nothing | Baseline — run it, see variance |
| `prompts/v2_role.txt` | Role + persona | Narrows the model's "region" |
| `prompts/v3_format.txt` | Output schema | Machine-parseable every time |
| `prompts/v4_fewshot.txt` | One example | Show > tell |
| `prompts/v5_constraints.txt` | Negative instructions | Close the escape hatches |

---

## Examples: same agent, three frameworks

The prompt engineering doesn't change across frameworks — only the slot names do.

| Framework | File | Key concept shown |
|-----------|------|------------------|
| Anthropic SDK | `examples/raw_api/triage_agent.py` | `system` param, `tool_choice`, XML input tagging |
| LangChain | `examples/langchain/triage_agent.py` | `ChatPromptTemplate`, `bind_tools`, LCEL chain |
| CrewAI | `examples/crewai/triage_agent.py` | `role`/`goal`/`backstory` = system prompt |

All three produce the same structured output: `{ category, urgency, summary }`.

---

## Advanced techniques

| File | Technique | When to use |
|------|-----------|-------------|
| `advanced/chain_of_thought_example.md` | Reasoning scaffold | Multi-step tasks where errors are costly |
| `advanced/multi_agent_orchestrator.py` | Orchestrator → specialists | When one agent doing everything causes drift |
| `advanced/rag_grounded_prompt.md` | Grounded retrieval | Prevent model blending retrieved facts with training data |
| `advanced/self_critique_loop.py` | 2-pass classify + audit | High-stakes outputs: refunds, escalations, customer-facing actions |

---

## Security

Assume someone will try to break your prompt. Three distinct threats:

| Threat | What it is | File |
|--------|-----------|------|
| **Injection** | Malicious instruction smuggled in via ticket/tool data | `security/injection_examples.md` |
| **Leaking** | Attacker extracts your system prompt verbatim | `security/injection_examples.md` |
| **Jailbreaking** | Roleplay / hypothetical framing to bypass constraints | `security/injection_examples.md` |

Defense layers that hold in production: `security/mitigations_checklist.md`

---

## Setup

```bash
pip install anthropic langchain langchain-anthropic crewai python-dotenv
```

```bash
cp .env.example .env
# add your ANTHROPIC_API_KEY
```

```bash
# Run any example
python examples/raw_api/triage_agent.py
python examples/langchain/triage_agent.py
python examples/crewai/triage_agent.py

# Advanced
python advanced/multi_agent_orchestrator.py
python advanced/self_critique_loop.py
```

---

## The six things to check in every prompt

1. **Clarity & specificity** — exact task, not a vague gesture
2. **Role / persona** — which region of the model's training to activate
3. **Context** — the *why*, when it changes the answer
4. **Examples (few-shot)** — one good example beats three sentences of instruction
5. **Output format** — exact shape, enforced at the API level via tool schemas
6. **Negative constraints** — what to leave out, not just what to include

These don't change whether you're in a chat window or building a pipeline running 100k times a day. The engineering bar changes — the principles don't.

---

## General usage vs. AI engineering

| | General usage | AI engineering |
|---|---|---|
| Run count | Once, by a human | Thousands/millions, by code |
| Output consumer | A person reads it | Another program parses it |
| Format | Whatever reads well | Strict schema / tool call |
| Cost awareness | Irrelevant | Tokens = $ and latency |
| Adversarial input | Not a concern | Assume hostile input |
| Failure recovery | You just re-ask | Must self-recover or fail safely |
| Versioning | None | Prompts are versioned like code |

---

## Contributing

Clone it, break it, make the triage agent worse then better. PRs welcome.
