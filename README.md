# The Practical Guide to Agentic AI Design Patterns

*Engineering Reference*

**Created by:** Raja Abimanyu N — Data Scientist | AI & Applied Machine Learning

Building a capable AI agent is less about wiring a model to a set of tools and more about choosing the right control structure — how the agent reasons, acts, and recovers. This guide walks through ten patterns: what each one does, when it earns its place, where it breaks, and how to combine them.

**What's inside**

1. Sequential Workflow — fixed, predictable pipelines
2. Tool Use — the capability layer beneath everything
3. ReAct — reason, act, observe, repeat
4. Planning — structure first, then execute
5. Reflection — generate, critique, refine
6. Multi-Agent — specialists under a coordinator
7. Routing — classify, then dispatch *(new)*
8. Memory-Augmented — agents that remember *(new)*
9. Human-in-the-Loop — approval gates and escalation *(new)*
10. Guardrails & Safety — bounded, policy-aware agents *(new)*

Plus: combining patterns · a pattern-selection cheat sheet · common anti-patterns to avoid.

---

## How to Read This Guide

Every pattern below is described the same way so you can compare them quickly. **What it does** explains the mechanism. **When to use it** lists the conditions that make the pattern a good fit. **The trade-off** is what you give up. **Common problem** is the failure you should expect to debug. **Best practice** and **Implementation note** are the things experienced teams do by default. Each card closes with **Pairs well with**, because real systems almost never use a single pattern in isolation.

> **The one rule that matters most**
> Start with the simplest pattern that could possibly work, and add complexity only when a concrete failure forces you to. Most agent projects fail from over-engineering — a routing layer, three sub-agents, and a planner wrapped around a task that a single ReAct loop would have solved. Complexity is a cost you pay on every request, in latency, money, and debugging time.

---

# The Ten Patterns

## 1. Sequential Workflow

*For tasks with a known, predictable path*

![Sequential Workflow workflow diagram](images/sequential-workflow-workflow.png)

**What it does.** The agent moves through a fixed series of steps in a set order. Nothing is decided at runtime about *which* step comes next — the path is hard-coded, like a production line where every station knows its neighbours.

**Example — Invoice processing:** Extract fields → validate the data → write to the database → send a confirmation email.

**When to use it**

- The full process is known before execution starts
- Edge cases are rare or caught by deterministic code
- You need fast, repeatable, auditable results
- Cost matters — this uses the fewest model calls

**The trade-off**

- Zero flexibility — anything unexpected breaks the run
- Rigidity is the point: it is a feature for stable tasks, a liability for fluid ones

**Best practice.** Let ordinary code handle execution and orchestration; reserve the model only for the steps that genuinely need reasoning or generation. Keep deterministic steps and decision points clearly separated — it keeps the system fast, cheap, and easy to test.

**Implementation note.** Make each step idempotent and independently retryable, and persist state between steps. If step 3 fails, you want to resume from step 3 — not re-run the whole chain and double-charge a customer.

**Pairs well with:** Tool Use (each step calls a tool), Human-in-the-Loop (insert an approval step), Guardrails (validate inputs at the boundary).

---

## 2. Tool Use

*For agents that must reach beyond their context window*

![Tool Use workflow diagram](images/tool-use-workflow.png)

**What it does.** Gives the agent the ability to call functions, query databases, hit APIs, run code, or retrieve documents. Without tools, an agent can only reason over what is already in its prompt. Tool use is the foundation every other pattern sits on.

**Example — mapping intent to action:** "What's the weather?" → call a weather API. "Find this user" → query the database. "Run this test" → execute code in a sandbox.

**When to use it**

- The task needs current information or external state
- The agent must act on systems outside its context
- You need real-time data or dynamic decisions
- Almost every real-world task — tools are near-mandatory

**The trade-off**

- Tool design becomes your bottleneck
- Vague contracts and unclear descriptions confuse the model
- Every tool is a new attack surface and failure mode

**Best practice.** Tools are a capability layer, not a reasoning pattern — a ReAct agent with tools is still ReAct; a planner with tools is still planning. Treat tool descriptions as prompt engineering: clear names, typed inputs, explicit outputs, and worked examples in the description.

**Implementation note.** Return errors as structured, actionable messages the model can recover from ("city not found, try a postal code") rather than raw stack traces. Keep the tool count small — a dozen sharp tools beats forty fuzzy ones, because every extra tool dilutes selection accuracy.

**Pairs well with:** every other pattern — this is the substrate. Especially Guardrails (sandbox dangerous tools) and Human-in-the-Loop (gate destructive actions).

---

## 3. ReAct (Reason & Act)

*For tasks where you only know the starting point*

![ReAct (Reason & Act) workflow diagram](images/react-reason-act-workflow.png)

**What it does.** A loop of **Reason → Act → Observe → Repeat**. The agent thinks about what to do next, takes an action with a tool, reads the result, and decides the following step. It discovers the path one move at a time, adapting to feedback instead of following a script.

**Example — customer support:**

1. "I received the wrong item."
2. Reason: "I should check the order."
3. Act: query the order database.
4. Observe: order #12345 shipped the wrong SKU.
5. Reason: "Check the warranty, then offer a replacement."
6. Act: present replacement options.

**When to use it**

- The solution path is unknown in advance
- The task is exploratory — research, debugging, triage
- Each step depends heavily on the previous result
- Multiple iterations are acceptable for latency

**The trade-off**

- Can loop indefinitely without a clear stop condition
- May revisit the same questions and burn compute
- Harder to predict cost and latency per request

**Common problem.** Excessive looping — the agent keeps trying variations of the same action. Fix it with explicit stopping conditions, a hard iteration cap, better-structured tool outputs, or by switching to Planning if real structure exists.

**Best practice.** Define what "done" looks like and give the agent an unambiguous success condition. Structure every tool output so it carries information that actually advances the task — a dead-end result invites a loop.

**Implementation note.** Always set a maximum-iteration budget with a graceful exit ("I could not resolve this; escalating"). Log every reason/act/observe triple — when a ReAct agent misbehaves, the trace is the only way to see *why*.

**Pairs well with:** Planning (ReAct runs inside each planned stage), Reflection (critique the final answer), Memory (recall prior turns).

---

## 4. Planning

*For complex tasks with identifiable structure*

![Planning workflow diagram](images/planning-workflow.png)

**What it does.** Before acting, the agent drafts a plan — "first A, then B, then C" — defining stages and their dependencies. It then executes each stage, handling local details with ReAct-style reasoning as needed.

**Example — shipping a feature:**

1. Plan: Design → Implement → Test → Deploy.
2. Execute: design the API, write the code, write tests, push to production.
3. Each stage adapts locally, but the overall arc is fixed up front.

**When to use it**

- The task's structure can be identified before starting
- Major dependencies between stages are clear
- You want to avoid mid-execution surprises
- The task is large or genuinely multi-stage

**The trade-off**

- Adds upfront cost and a layer of rigidity
- If reality diverges from the plan, the agent stalls
- When structure only emerges mid-task, the plan misleads

**Common problem.** Plan abandonment — the agent writes a plan and then ignores it. That is a signal the task is less structured than you assumed. Switch to ReAct-only, or use lightweight planning that is allowed to be revised.

**Best practice.** Use planning for the high-level skeleton and ReAct inside each stage. This hybrid gives you upfront clarity plus local flexibility — the best of both.

**Implementation note.** Make the plan a living document the agent can re-plan against after each stage, rather than a frozen contract. Add an explicit "re-plan if reality diverges" checkpoint so a single surprise does not derail the whole run.

**Pairs well with:** ReAct (per-stage execution), Multi-Agent (assign stages to specialists), Human-in-the-Loop (approve the plan before execution).

---

## 5. Reflection

*For high-stakes outputs where quality beats speed*

![Reflection workflow diagram](images/reflection-workflow.png)

**What it does.** The agent produces an output, then critiques it: "Is this correct? Does it meet the criteria? What is wrong?" If problems exist, it refines and retries. This **generate → critique → refine** cycle lifts quality at the cost of extra calls.

**Example — code generation:**

1. The agent writes a function.
2. A critic asks: edge cases handled? efficient? on style?
3. If issues are found, the agent revises.
4. Repeat until the quality bar is met.

**When to use it**

- Output quality matters more than response time
- Clear evaluation criteria exist (valid SQL, correct logic)
- Errors are expensive — deployed code, client documents
- Extra latency is acceptable

**The trade-off**

- Adds latency and cost from extra model calls
- Useless when criteria are vague ("make it nicer")
- Pointless if the critic just agrees with the generator

**Common problem.** Reflection that does not improve anything — the critique cycles produce no real change. Usually the criteria are too fuzzy or the critic is too aligned with the generator. Use a different model or be explicit about what good means.

**Best practice.** Make the critique genuinely independent: a different system prompt, ideally a different model. Be concrete about quality — "check SQL syntax, query performance, and injection safety," not "review this."

**Implementation note.** Cap the number of refinement rounds (two or three is usually enough — quality plateaus fast) and stop early once the critic returns no actionable issues. Where possible, replace the LLM critic with a hard check — a compiler, a test suite, a schema validator — which is cheaper and objective.

**Pairs well with:** Tool Use (run tests as the critic), Planning (reflect at stage boundaries), Multi-Agent (a dedicated critic agent).

---

## 6. Multi-Agent

*For tasks too big or too specialised for one agent*

![Multi-Agent workflow diagram](images/multi-agent-workflow.png)

**What it does.** The problem is decomposed across specialised agents. A coordinator routes work to specialists, agents run in parallel or in sequence, and their results are merged back into one answer.

**Example — contract analysis:** A coordinator decides what is needed; a legal agent interprets clauses; a financial agent analyses pricing and terms; a risk agent flags red flags — and the outputs merge into one comprehensive report.

**When to use it**

- Different parts need genuinely different expertise
- Work can run in parallel to save wall-clock time
- A single agent's context window is too small
- Specialisation measurably improves quality

**The trade-off**

- Coordination overhead and shared-state management
- More failure points and routing decisions
- Most single-agent systems fail from over-engineering, not from lacking agents

**Common problem.** Routing failures — the coordinator sends work to the wrong specialist, or outputs do not combine cleanly. Use deterministic routing rules for predictable cases instead of leaving every decision to an LLM.

**Best practice.** Only reach for multi-agent when there is a clear bottleneck that specialisation actually removes. Ask honestly: does this task need different reasoning styles, or am I just adding moving parts?

**Implementation note.** Give every agent a narrow, explicitly bounded role and a strict output schema so the merge step is mechanical. Define what happens when a sub-agent fails or contradicts another — silent disagreement between agents is a top source of subtle, hard-to-trace bugs.

**Pairs well with:** Routing (the dispatch mechanism), Planning (the coordinator plans the decomposition), Reflection (a critic agent reviews the merge).

---

## 7. Routing *(new)*

*For one entry point that serves many different request types*

![Routing workflow diagram](images/routing-workflow.png)

**What it does.** A lightweight classifier inspects each incoming request and dispatches it to the handler best suited to it — a specific prompt, tool, model, or sub-agent. Routing separates the cheap decision of *what kind of problem this is* from the expensive work of solving it.

**Example — a support assistant:** A billing question routes to a billing agent with database access; a how-to question routes to a RAG agent over the docs; an angry message routes straight to a human. One front door, three very different paths.

**When to use it**

- Requests fall into distinct categories with different needs
- A single mega-prompt is becoming bloated and unreliable
- You want to send easy queries to cheap models, hard ones to strong models
- Different categories need different tools or data sources

**The trade-off**

- A misroute sends the request down the wrong path entirely
- Adds one classification call before any real work begins
- Ambiguous or mixed requests do not fit cleanly into one bucket

**Common problem.** Brittle categories — real requests blur boundaries, and the classifier guesses. Add an explicit "general / unsure" fallback route, and log low-confidence routings so you can refine the categories with real data.

**Best practice.** Keep the router small and fast — classification only, no problem-solving. Use deterministic rules (keywords, regex, metadata) for the obvious cases and reserve the model for genuinely ambiguous ones. Always provide a default route.

**Implementation note.** Have the classifier return a confidence score, not just a label; below a threshold, fall back to a safe general handler or ask a clarifying question. Routing is the cheapest place to add observability — the routing distribution tells you what your users actually ask for.

**Pairs well with:** Multi-Agent (routing is its dispatch layer), Sequential Workflow (route into the right pipeline), Guardrails (route unsafe input to a refusal path).

---

## 8. Memory-Augmented *(new)*

*For agents that must remember across turns or sessions*

![Memory-Augmented workflow diagram](images/memory-augmented-workflow.png)

**What it does.** The agent is given storage beyond its context window. **Short-term memory** carries state within a task or conversation; **long-term memory** — usually a vector store or database — persists facts, preferences, and past outcomes across sessions, retrieved on demand into the prompt.

**Example — a personal assistant:** It recalls that you prefer morning meetings, that last week's report used a specific template, and that a particular client must always be cc'd — without you restating any of it.

**When to use it**

- Interactions span multiple turns or sessions
- The agent should learn user preferences over time
- Past decisions or outcomes should inform new ones
- Relevant context exceeds what fits in one prompt

**The trade-off**

- Stale or wrong memories actively mislead the agent
- Retrieval quality becomes a core reliability factor
- Stored personal data raises privacy and compliance duties

**Common problem.** Memory pollution — the store fills with irrelevant, duplicated, or outdated entries, and retrieval surfaces noise. Be selective about what you write, attach timestamps, and expire or re-validate old memories.

**Best practice.** Separate the three jobs — *writing* (decide what is worth keeping), *retrieving* (pull only what is relevant now), and *forgetting* (prune or supersede). Treat memory as curated, not as an append-only log.

**Implementation note.** Inject only the top few most relevant memories per turn — flooding the prompt hurts more than it helps. Keep memory writes auditable and let users view, correct, or delete what the agent has stored about them.

**Pairs well with:** ReAct (recall prior steps), Tool Use (the store is a tool), Human-in-the-Loop (let users edit memory directly).

---

## 9. Human-in-the-Loop *(new)*

*For consequential actions where a person must stay in control*

![Human-in-the-Loop workflow diagram](images/human-in-the-loop-workflow.png)

**What it does.** The agent pauses at defined checkpoints and waits for a human to approve, edit, or reject before continuing. It can also escalate — handing the whole task to a person when confidence is low or stakes are high. The agent proposes; the human disposes.

**Example — an outbound email agent:** It drafts a reply to a customer, but the message is held for a human to approve or tweak before it sends. Routine drafts move fast; nothing irreversible happens unattended.

**When to use it**

- Actions are costly, irreversible, or legally significant
- Regulation or policy requires human accountability
- The agent is new and you are still building trust in it
- Edge cases need judgment the model cannot be trusted with yet

**The trade-off**

- Human review reintroduces latency and a throughput ceiling
- Too many prompts cause rubber-stamping — approval without reading
- You must build review UI and escalation paths, not just the agent

**Common problem.** Approval fatigue — reviewers asked to confirm everything stop reading and click yes. Gate only what truly matters, and give the reviewer enough context to make a real decision in seconds.

**Best practice.** Tie the checkpoint to risk, not to habit: auto-approve low-stakes, reversible actions and reserve human review for the consequential ones. Let the threshold move — tighten it for a new agent, loosen it as the track record proves out.

**Implementation note.** Present the human with the proposed action, the agent's reasoning, and a confidence signal — not a yes/no with no context. Log every approval and override; that record is both your audit trail and your best training data.

**Pairs well with:** Planning (approve the plan up front), Guardrails (escalate anything that trips a rule), Sequential Workflow (an approval step in the chain).

---

## 10. Guardrails & Safety *(new)*

*For keeping an agent inside safe, predictable boundaries*

![Guardrails & Safety workflow diagram](images/guardrails-safety-workflow.png)

**What it does.** A layer of checks around the agent that constrains what goes in and what comes out. **Input guardrails** screen for unsafe, off-topic, or adversarial requests; **output guardrails** validate the agent's response before it reaches the user or a system; **action guardrails** restrict which tools can run and with what arguments.

**Example — a database-querying agent:** Input check: reject prompt-injection attempts. Action check: allow read-only SQL, block writes and drops. Output check: scrub personal data before it is returned. The agent stays useful but cannot do real damage.

**When to use it**

- The agent is user-facing or handles untrusted input
- It can take actions with real-world consequences
- You operate under compliance, privacy, or brand constraints
- Effectively every production agent — this is rarely optional

**The trade-off**

- Over-strict rules block legitimate requests and frustrate users
- Each check adds a little latency and engineering surface
- Guardrails reduce risk — they never eliminate it

**Common problem.** Relying on the model to police itself — "please don't do X" in the prompt is a request, not a control. Enforce hard limits in deterministic code outside the model, where they cannot be argued away.

**Best practice.** Defence in depth: combine input, output, and action checks rather than trusting one layer. Make the safe path the easy path — least-privilege tools, sandboxed execution, allow-lists over deny-lists.

**Implementation note.** When a guardrail trips, fail in a defined way — a safe refusal, a fallback, or an escalation to a human — never a silent or undefined state. Log every trip; the pattern of what gets blocked reveals both attacks and over-tuned rules.

**Pairs well with:** Routing (route unsafe input away), Human-in-the-Loop (escalate on a trip), Tool Use (scope and sandbox every tool).

---

# Combining Patterns in Real Systems

These patterns are not rivals — production agents layer several of them. The patterns split cleanly into two groups, and a healthy system usually draws from both.

- **Reasoning patterns** decide how the agent thinks: Sequential Workflow, ReAct, Planning, Reflection, Multi-Agent. A system normally has one dominant reasoning pattern, sometimes nested (Planning on the outside, ReAct inside each stage).
- **Structural patterns** shape the system around that reasoning: Tool Use, Routing, Memory, Human-in-the-Loop, Guardrails. These stack freely — you can and often should use all five at once.

> **A worked example — an enterprise support agent**
> A request arrives and hits **Guardrails** (screen for injection and abuse). It passes to **Routing** (billing, technical, or account question?). The billing route runs a **ReAct** loop with **Tool Use** against the billing API, drawing on **Memory** for the customer's history. Before any refund is issued, **Human-in-the-Loop** holds it for approval. The final reply passes an output **Guardrail** before it reaches the customer. Six patterns, one coherent system — each one earning its place.

The discipline is to add each layer only when a real failure or requirement demands it. Start with ReAct plus Tool Use plus basic Guardrails; add Routing when the prompt sprawls; add Memory when users repeat themselves; add Human-in-the-Loop when an action becomes irreversible.

---

# Pattern-Selection Cheat Sheet

Match the situation in front of you to a starting pattern. Treat it as a default to refine, not a verdict.

| If your situation is… | Start with | Watch out for |
|---|---|---|
| The steps are fixed and known up front | **Sequential Workflow** | Anything unexpected breaks the chain |
| The agent needs external data or systems | **Tool Use** (always) | Vague tool contracts confuse the model |
| You only know the start, not the path | **ReAct** | Endless looping without a stop condition |
| The task is large but has clear structure | **Planning** + ReAct per stage | The agent abandoning its own plan |
| Output quality is critical and checkable | **Reflection** | A critic that just agrees with the generator |
| The work needs distinct kinds of expertise | **Multi-Agent** | Coordination overhead; over-engineering |
| One entry point, many request types | **Routing** | Misroutes and blurry categories |
| The agent must remember across turns | **Memory-Augmented** | Stale or polluted memories |
| Actions are costly or irreversible | **Human-in-the-Loop** | Approval fatigue and rubber-stamping |
| The agent is user-facing or in production | **Guardrails** (always) | Trusting the model to police itself |

---

# Common Anti-Patterns to Avoid

Most agent failures are not exotic. They are the same handful of mistakes, repeated.

- **Over-engineering.** Wrapping a routing layer, three sub-agents, and a planner around a task one ReAct loop would solve. Complexity is a tax on every request. Earn it.
- **Prompt-only safety.** Putting "never delete data" in the system prompt and calling it a control. Real limits live in code, outside the model.
- **No stop condition.** Launching a ReAct or Reflection loop with no iteration cap and no definition of done — then watching it spiral.
- **Toothless reflection.** A critic that shares the generator's model and prompt, so it nods along instead of catching anything. Make the critic independent.
- **Tool sprawl.** Forty overlapping, vaguely described tools. Selection accuracy collapses. A dozen sharp tools beats forty fuzzy ones.
- **LLM routing for deterministic decisions.** Paying for a model call to make a choice a keyword match or metadata lookup would make perfectly — faster, cheaper, and more reliably.
- **Memory as a junk drawer.** Writing everything to long-term memory with no curation, then drowning retrieval in noise.

---

*Adapted and expanded from "The Complete Guide to Agentic AI Design Patterns." This edition rewrites the original six patterns and adds four new ones (Routing, Memory-Augmented, Human-in-the-Loop, Guardrails & Safety), a pattern-combination section, a selection cheat sheet, and an anti-patterns list.*