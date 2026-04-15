---
created: 2026-04-15
type: draft
categories:
  - "[[X Writing]]"
  - "[[LinkedIn]]"
  - drafts
project: "[[Project - X Growth]]"
---

Related: [[X Writing Playbook]], [[X Content Frameworks]], [[LinkedIn Content Playbook]]

# Draft Variations — Agent Architecture Beats Model Choice

> "The worst trick the AI hype cycle pulled was making people think better models = better agents.
>
> The agents that actually work in production run on three things:
>
> 1. Memory that persists between sessions.
> 2. An evaluator that's separate from the executor.
> 3. Circuit breakers that stop it from spiraling.
> You can build all three with GPT-4o-mini and a JSON file. Architecture beats horsepower."

**What's weak:** Already the strongest draft in the batch. The structure is solid. What it lacks: a specific claim (how many production agents? what's the cost? how long has it run?), and the conclusion "architecture beats horsepower" is slightly abstract. These variations make it more concrete and give it personal proof.

---

## X / Twitter (5 formats)

---

### X1 — R4: Proof + Playbook

> I've shipped 3 production agents. None run on the best available model.
>
> Here's what actually makes them work:
>
> 1. Memory that persists between sessions — a JSON file and two lines of write logic
> 2. An evaluator separate from the executor — one model checks the other's output
> 3. Circuit breakers that stop loops before they spiral into billing surprises
>
> Built with GPT-4o-mini. Under $12/month in API costs. Zero failures in 90 days.
>
> Architecture beats horsepower. Steal this pattern.

**Format:** R4 — "3 agents" as the proof, numbered architecture components, real cost and uptime numbers. 2.4x bookmark ratio. Replace the numbers with your actuals.

---

### X2 — R6: Bold Prediction + Number

> By 2027, 80% of production AI agents will run on smaller models.
>
> Not because the big models get worse. Because engineers will finally learn that architecture is the constraint — not capability.
>
> The 3 patterns that separate working agents from broken ones:
>
> 1. Persistent memory — state that survives between sessions
> 2. Separate evaluator — quality gate between every step
> 3. Circuit breakers — stops the spiral before it costs you
>
> You can implement all three this weekend. GPT-4o-mini. A JSON file. Done.

**Format:** R6 — Bold prediction with number (80%, 2027), named constraint (architecture not capability), numbered list, specific implementation call. 2.4x bookmark ratio.

---

### X3 — R7: Direct Challenge (stronger version of the original)

> Your AI agent is probably broken for the same 3 reasons.
>
> It has no memory. So every session, it starts over.
> It has no evaluator. So it never checks its own output.
> It has no circuit breaker. So when it spirals, you pay.
>
> Better models don't fix any of this.
>
> GPT-4o-mini plus architecture beats GPT-4 with none.
>
> Fix the architecture.

**Format:** R7 — "Your agent is broken" opener (11 words), three specific diagnoses in parallel, direct correction. The original draft is this format — this version sharpens it with a personal command closer and the explicit contrast.

---

### X4 — R10: "If I Had This When I Started"

> If I'd seen this when I built my first agent, I'd have saved 3 weeks of debugging.
>
> The 3 architectural patterns that make AI agents work in production — not just demos:
>
> 1. Persistent memory: stores state in a JSON file, reads it at session start
> 2. Separate evaluator: second model checks output before it's passed downstream
> 3. Circuit breakers: token count + retry limit that hard-stops a spiral
>
> All three run on GPT-4o-mini. Total API cost: under $15/month.
>
> Save this. You'll use it.

**Format:** R10 — Time-travel framing ("3 weeks of debugging saved"), numbered patterns with specific implementation details, cost anchor, command closer. 2.6x bookmark ratio — highest of all formats.

---

### X5 — Oracle/Grenade

> GPT-4o-mini plus architecture beats GPT-4 with none.
>
> You're not constrained by the model.
>
> You're constrained by the pattern.

**Format:** Grenade — Three lines, compressed insight, nothing added. The statement is falsifiable enough to drive replies but true enough that engineers share it. Drives replies and saves equally.

---

## LinkedIn (5 formats)

---

### LI1 — Format 4: Curiosity Gap

> The model isn't why your AI agent fails.
>
> Most engineers debugging a broken agent immediately ask: do I need a better model? Smarter prompt? More tokens?
>
> The answer is almost never yes.
>
> Agents fail because of three gaps nobody talks about:
>
> 1. No persistent memory — every session starts blind
>    ↳ Fix: write session state to a JSON file, read it at startup
>
> 2. No separate evaluator — the agent grades its own output
>    ↳ Fix: second model as a quality gate between every step
>
> 3. No circuit breaker — no stop condition when it spirals
>    ↳ Fix: token count limit + retry cap that hard-stops the loop
>
> → I built 3 production agents with these patterns
> ↳ All 3 run on GPT-4o-mini
> → Under $12/month in API costs
> ↳ Zero failures in 90 days
>
> Architecture is the constraint. Not horsepower.
>
> What's the first thing you check when an agent misbehaves?
>
> ♻ Repost for any engineer building with AI agents

**Format:** F4 — Curiosity gap hook (41 chars — "The model isn't why your AI agent fails."), gap-deepening structure, numbered fixes with arrow implementation detail, personal proof, question + repost CTA. Avg 4,023 reactions — highest in the dataset.

---

### LI2 — Format 5: Number/Stat Lead

> 3 production agents. GPT-4o-mini. Under $12/month. 90 days without a failure.
>
> None of them run on the best available model.
>
> Because the model was never the constraint.
>
> The 3 architectural patterns that made them work:
>
> 1. Persistent memory
>    → State stored in a JSON file, read at session start
>    ↳ Without this: every session starts blind, every context must be re-established
>
> 2. Separate evaluator
>    → Second model checks output before it passes downstream
>    ↳ Without this: the agent grades its own work and confidently produces garbage
>
> 3. Circuit breakers
>    → Token count + retry limit that hard-stops any spiral
>    ↳ Without this: a bad loop runs until your API bill stops it
>
> → Total implementation time: one weekend
> ↳ Total ongoing cost: less than a Netflix subscription
>
> Better models don't solve any of these problems. The patterns do.
>
> What's the hardest part of your current agent architecture?
>
> ♻ Repost for any engineer still blaming the model for their agent's failures

**Format:** F5 — Number hook (79 chars — trim: "3 agents. GPT-4o-mini. $12/month. Zero failures in 90 days." at 59 chars), numbered patterns with arrow details, cost/time anchor, question + repost CTA. Avg 3,928 reactions.

---

### LI3 — Format 1: Short-Form Insight

> Better AI models don't fix broken agent architecture.
>
> This is the most expensive mistake I see engineers make.
>
> They ship an agent that fails. They upgrade the model. It still fails. They upgrade again.
>
> The issue was never the model.
>
> The 3 architectural gaps that actually cause agent failures:
>
> 1. No memory — agent forgets context between sessions
> 2. No evaluator — agent grades its own output incorrectly
> 3. No circuit breaker — agent loops until your bill stops it
>
> → All three are fixable with GPT-4o-mini and a JSON file
> ↳ No model upgrade required
> → I've run 3 production agents on this architecture for 90 days
> ↳ Zero failures. Under $12/month.
>
> The constraint is architecture. Not horsepower.
>
> What architecture pattern do you reach for first when an agent starts misbehaving?
>
> ♻ Repost for engineers chasing better models instead of better patterns

**Format:** F1 — Hook (53 chars), expensive mistake framing, numbered gaps, arrows with personal proof, question + repost CTA. Avg 2,710 reactions.

---

### LI4 — Format 2: Bold Claim Opener

> Better AI models won't fix a broken agent.
>
> This is the wrong question to ask when an agent misbehaves: "Should I upgrade the model?"
>
> The right question: "Does it have memory? Does it evaluate its own output? Does it have a stop condition?"
>
> The agents that actually work in production have three things:
>
> 1. Memory that persists between sessions — state doesn't vanish at session end
> 2. An evaluator that's separate from the executor — the agent doesn't grade its own work
> 3. Circuit breakers that stop spiraling — a hard cap on tokens and retries
>
> → I built all three with GPT-4o-mini and a JSON file
> ↳ Under $12/month in API costs
> → They've run in production for 90 days
> ↳ Zero failures
>
> Architecture beats horsepower. Every time.
>
> What's the most common reason you've seen an agent fail in production?
>
> ♻ Repost for engineers still looking for a better model when they need better architecture

**Format:** F2 — Bold hook (44 chars), reframe of the question, numbered architecture, arrows with proof, debate question. Avg 2,944 reactions.

---

### LI5 — Format 3: Generosity Play

> I'll give you the 3-component architecture that makes AI agents work in production.
>
> This runs on GPT-4o-mini. Total cost: under $15/month. Build time: one weekend.
>
> (Save this before continuing.)
>
> Component 1: Persistent Memory
> → Write session state to a JSON file at the end of every run
> → Read it at the start of every new session
> ↳ Your agent now has context across sessions without a vector database
>
> Component 2: Separate Evaluator
> → Second model call after every major step
> → Prompt: "Does this output achieve [goal]? What's missing?"
> ↳ Catches failures before they cascade downstream
>
> Component 3: Circuit Breakers
> → Set a hard token limit per session (I use 100K)
> → Set a retry cap per step (I use 3)
> → On breach: log, stop, and alert — don't let it run
> ↳ Protects your bill and your data
>
> → Total: 3 components, one JSON file, under $15/month
> ↳ Better model upgrades won't give you any of this
>
> Which component are you building first?
>
> ♻ Repost for anyone building AI agents

**Format:** F3 — Promise hook (84 chars — trim: "The 3 components that make AI agents work in production." at 56 chars), numbered components with arrow implementation details, cost anchor, question + repost CTA. Avg 1,933 reactions. Very high save rate for technical reference content.

---

## Picking one

| Format | Platform | Strength | Save signal |
|--------|----------|----------|-------------|
| X1 | X | Personal proof + numbered pattern | High (2.4x) |
| X2 | X | Bold prediction, drives debate | High (2.4x) |
| X3 | X | Stronger version of original draft | High |
| X4 | X | Time-travel framing, highest ratio | Very high (2.6x) |
| X5 | X | Ultra-shareable, quotable grenade | Medium |
| LI1 | LinkedIn | Curiosity gap — highest avg reactions | Very high |
| LI2 | LinkedIn | Numbers hook, deep implementation | Very high |
| LI3 | LinkedIn | All-round insight | High |
| LI4 | LinkedIn | Bold claim, drives debate | High |
| LI5 | LinkedIn | Technical reference, high saves | Very high |

Top picks: **X4** for Twitter — the "If I'd seen this" framing with specific implementation details and a cost anchor is the clearest bookmark candidate. **LI1** for LinkedIn — the curiosity gap format ("The model isn't why your AI agent fails") is the highest average-reaction format in the dataset, and this topic fits it perfectly.
