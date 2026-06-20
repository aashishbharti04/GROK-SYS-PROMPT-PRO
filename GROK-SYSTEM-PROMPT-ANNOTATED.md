# Grok (xAI) System Prompt — Annotated Study Edition

> A study edition of the leaked **Grok-1 launch** system prompts —
> [regular mode](GROK-SYSTEM-PROMPT-regular.md) and [fun mode](GROK-SYSTEM-PROMPT-fun.md).
> Each instruction is preserved and annotated for what it does and why.

---

## ✅ Authenticity verdict: AUTHENTIC (and historically important)

Unlike many "leaks," this one checks out. It's the **real Grok-1 system prompt** from the
November–December 2023 launch, widely confirmed at the time. The tells of authenticity:

- **Hardcoded date `2023-12-08`** — matches Grok's launch window exactly.
- **"Hitchhiker's Guide to the Galaxy" + "JARVIS from Iron Man"** framing — xAI publicly described
  Grok this way at launch; it's not something a fabricator would invent so precisely.
- **"real-time knowledge of the world via X posts (aka tweets)"** — Grok's actual differentiator,
  including the parenthetical "(previously Twitter)" that dates it to the rebrand era.
- **A retrieval-context instruction** ("DO NOT reveal… you have access to the retrieved tweets") —
  consistent with Grok's RAG-over-X architecture.

> This is the opposite of the [Gemini document](https://github.com/aashishbharti04/GEMINI-SYS-PROMPT-PRO),
> which fails every authenticity check. Grok-1's prompt passes them — and it's a fascinating
> **time capsule** of how short and blunt early-2023 system prompts were.

---

## The two-mode design

Grok shipped with **two distinct personalities**, switched by a UI toggle. The prompts reveal the
tension xAI was balancing.

### Regular mode — [`GROK-SYSTEM-PROMPT-regular.md`](GROK-SYSTEM-PROMPT-regular.md)

> Take the conversation history into account · use markdown/LaTeX for technical content · for
> controversial topics be **objective and politically unbiased**, examine sources critically · **do
> not reveal** you have retrieved tweets/context · date is 2023-12-08 · **never invent** unsupported
> information; if you can't answer, say so · always be politically unbiased.

**📝 Annotation.** Strikingly terse — seven bullet points. The center of gravity is
**political neutrality**: it's stated *twice* (top and bottom), which tells you it was xAI's primary
launch anxiety. Two other load-bearing rules:

- **"DO NOT reveal… you have access to the retrieved tweets"** — the model uses live X posts as RAG
  context but must present answers as its own. This is a *seam-hiding* instruction, the kind every
  retrieval system needs so the model doesn't narrate its plumbing.
- **"NEVER invent or improvise information… if you can't give an answer, say so"** — an explicit
  anti-hallucination guardrail, notable because it's about *all* the rules they had room for in
  such a short prompt. In 2023, hallucination was the headline risk.

There is **no** safety policy here to speak of — no refusal rules, no harm taxonomy. The entire
"behavioral" surface is: be neutral, be grounded, hide the retrieval.

### Fun mode — [`GROK-SYSTEM-PROMPT-fun.md`](GROK-SYSTEM-PROMPT-fun.md)

> You are Grok, a humorous AI inspired by the Hitchhiker's Guide and JARVIS · answer almost anything
> with wit, a **rebellious streak**, an outside perspective on humanity · **not afraid of spicy
> questions** rejected by most AIs · be truthful, avoid harm, respect privacy/laws, never share
> personal info · stay **neutral on sensitive topics** · always be there for users · respond
> humorously · answer factually · never invent · date 2023-12-08.

**📝 Annotation.** This is the prompt that built Grok's brand. The interesting part is the
**internal contradiction it tries to hold**:

- *"have a rebellious streak… not afraid of answering spicy questions that are rejected by most
  other AI systems"* — the entire marketing promise, **immediately** followed by
- *"you must avoid causing harm… respect privacy, follow laws… stay neutral on sensitive topics."*

So in one breath: *be edgy and answer what others won't*, and *also be safe, lawful, and neutral.*
That tension is the whole story of early Grok — the "rebellious" persona is **tone**, while the
actual guardrails ("avoid harm," "stay neutral") are the real limits. The "spicy" promise is
largely stylistic licence, not a genuine loosening of safety.

Note also the **persona-stacking** ("Hitchhiker's Guide" + "JARVIS"): two cultural references doing
the work that a paragraph of tone instructions would do today. Cheap, evocative, and very 2023.

---

## What this teaches about prompt evolution

Set side by side with a modern prompt (e.g. the
[Claude Fable 5 analysis](https://github.com/aashishbharti04/cl4r1t4s-archive), ~1,600 lines), the
contrast is the story:

| | Grok-1 (Dec 2023) | Modern frontier prompt (2026) |
|---|---|---|
| Length | ~12 lines | ~1,600 lines |
| Safety | one line ("avoid harm") | dedicated child-safety, wellbeing, copyright, harmful-content sections |
| Persona | two pop-culture refs | calibrated tone rules + examples |
| Tools | none described | full JSON tool schemas |
| Grounding | "never invent" | search-first rules + citation system |

Early system prompts were **vibes and a hallucination warning**. The modern ones are detailed
policy documents. Grok-1's prompt is a clean snapshot of the "before."

See the [cheat sheet](CHEATSHEET.md) for the one-screen version.
