# Claude Support Chatbot — Intent Classification + Human Handoff

**A customer-support chatbot that separates *understanding* from *answering*: Claude classifies what the user wants, deterministic logic produces the reply, and it hands off cleanly to a human when it can't help.**

`Python` · `Flask` · `Claude API` · `State machine`

---

## The problem

Most support bots let the LLM both *interpret* the question and *write* the answer. That's how you get confident, wrong replies — a bot inventing a refund policy or a shipping time. For support, the answer has to come from your real data, every time.

This bot is built so the model **never** writes the facts.

## What it does

Handles the core support flows end-to-end — order tracking, returns/exchanges, recommendations, and human handoff — with natural-language understanding and a clean fallback when it's out of scope.

```
User message
     │
     ▼
[ Claude ]  →  classify intent  +  extract details (e.g. order #)
     │
     ▼
[ State machine ]  →  drives the flow (ask for missing info, guide, hand off)
     │
     ▼
[ Templates + data ]  →  the actual reply, built only from known data
```

- **Claude reads, doesn't answer.** It maps "where's my package?" and "track my order" to the same intent and pulls out the order number — handling phrasing variations naturally.
- **Deterministic replies.** Every user-facing answer is built from templates + a defined data source, so statuses, policies, and timing are always exactly right — never hallucinated.
- **Guided flows via a state machine.** Asks for the order number when it's missing, walks the clarifying questions for a recommendation, and transitions to a *Live Agent* state on handoff.
- **Graceful fallback.** No API key? It drops to a keyword classifier so it still runs. Out of scope? It says so and offers a human.

## Why this architecture

| Concern | How it's handled |
|---|---|
| Hallucinated facts | LLM is fenced to classification only; replies come from data |
| Messy real phrasing | Claude handles intent + slot extraction |
| Multi-turn flows | Explicit state machine, not prompt-juggling |
| "I don't know" | First-class fallback + human handoff state |

## Tech stack

- **Python + Flask** — app + chat UI
- **Claude API** — intent classification and slot extraction
- **Custom state machine** — conversation flow control
- **Template + data layer** — the single source of truth for every answer

## Honest scope

This is a **demo-grade build running on mock data** — it's wired to a sample dataset to show the architecture, not yet connected to a live company's real order/ticket system. The design is the point: pointing it at a real backend (order API, help-desk) is the integration step, and the classification/handoff structure is built to take it.

## Source code

The source is private. Happy to demo it live or walk through the code on a call.

---

*Built by Nico Vernieri — Python + Claude API automation. Chatbots, agentic workflows, and API integrations for SMBs.*
