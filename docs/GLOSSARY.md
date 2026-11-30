# Glossary & Diagrams — agents from zero

Written for someone meeting these words for the first time.

Companion to [`EXPLAINER.md`](EXPLAINER.md) (why this server makes its choices),
[`TRACE.md`](TRACE.md) (real captured span trees).

---

## What an agent is

A plain LLM can only talk. Ask it "how does CSAT compare across our plans?" and it either
says it does not know, or — worse — **invents plausible numbers**.

An agent is an LLM given **tools**, so it can go and find out.

| Word | Means |
|---|---|
| **agent** | an LLM that can call tools and act on the results |
| **tool** | a function the model is allowed to request. Search, a SQL query, a calculator |
| **tool call** | the model asking for a tool to be run, with arguments |
| **agent loop** | think -> call a tool -> see the result -> think again -> ... -> answer |

**The critical detail:** the model never runs anything. It *asks*.

```
MODEL says:      "please call query_tickets with this SQL"
YOUR CODE runs:  actually executes it
YOUR CODE hands back: the rows
```

That is why an agent can be made safe — the model is asking you to unlock the door, and
your code decides.

---

## The four tools here

| Tool | What it does | Can it change anything? |
|---|---|---|
| `web_search` | looks things up in a bundled corpus (or Tavily) | no |
| `query_tickets` | runs read-only SQL over ticket data | no |
| `calculator` | arithmetic | no |
| `save_report` | **writes a file** | **yes — the only write** |

Three read, one writes. That asymmetry is the whole security story.

---

## Why a graph, not a while loop

The obvious implementation is a loop. It works until you need to pause for human approval.

| Word | Means |
|---|---|
| **state** | everything the run knows so far — question, plan, results, step count |
| **typed state** | that state defined explicitly, as a dict with known fields |
| **checkpoint** | saving the state so it can be reloaded later |
| **interrupt** | deliberately pausing the run mid-graph |
| **resume** | reloading a checkpoint and carrying on from exactly that point |
| **graph** | named steps (nodes) with explicit transitions between them |
| **node** | one named step. This graph has four |
| **LangGraph** | the library that runs such a graph and handles checkpointing |

**The problem with a loop:** the agent's position lives in the Python stack — local
variables inside a running function. To pause for approval you would have to keep that
function alive, holding an HTTP connection open for minutes, and lose everything if the
process restarts.

**You cannot save a Python stack and reload it tomorrow.** A typed state object you can.

---

## The four nodes

```
PLAN  ->  ACT  ->  OBSERVE  ->  REFLECT
decide    do       look        check
```

| Node | What it does |
|---|---|
| **plan** | decide the sequence of steps. Emits `plan` and `thinking` events |
| **act** | resolve arguments, then run one tool. Checks write capability first |
| **observe** | fold the tool result into state |
| **reflect** | done, or go round again? Also where the step budget is checked |

Why four and not one: each has a different failure mode and a different guard. Tool
timeouts belong in `act`; the loop limit belongs in `reflect`, because it is about the
loop rather than about one call.

---

## The guards

| Word | Means |
|---|---|
| **guard** | a hard limit enforced in code, not requested in a prompt |
| **max_steps = 8** | the run cannot take more than 8 steps. Checked in `reflect` |
| **tool_timeout_s = 10** | a hanging tool cannot hang the agent |
| **tool_retries = 2** | retry a failed tool twice |
| **backoff = 0.25s** | wait a moment between retries |
| **transient error** | might work next time — a timeout, a dropped connection. **Retry** |
| **permanent error** | will fail identically — a bad argument, a mistyped table name. **Do not retry** |

```python
PERMANENT = (ValueError, TypeError, KeyError, ValidationError)
```

**Why the distinction matters:** retrying `SELECT * FROM ticekts` three times produces the
same typo three times, burns the step budget and hides the real problem. The model should
be told its argument was wrong immediately, so it can fix it.

**Retries are for timeouts and transport, never for "the model wrote a bad argument."**

The guards sit *between* the graph and the tools, so a new tool inherits them just by
existing — you cannot forget to add them.

---

## Human-in-the-loop

| Word | Means |
|---|---|
| **human-in-the-loop (HITL)** | a person must approve before something happens |
| **approval gate** | the point in the graph where it pauses |
| **halt_reason** | why the run stopped: `completed`, `max_steps`, `rejected`, `no_plan`, `tool_failed` |

The `act` node checks whether the tool is write-capable. If it is, it calls `interrupt()`.
The state is checkpointed, the HTTP request **ends** — nothing held open — and the run
waits. On approval the state is reloaded and execution resumes.

**Rejection is a legitimate outcome, not an error.** `halt_reason = "rejected"` is distinct
from `tool_failed`, which means rejection rate becomes measurable — and that is a quality
signal on the agent. If humans reject most of what it proposes, the agent is wrong, not
the gate.

---

## The supervisor and specialists

| Word | Means |
|---|---|
| **multi-agent** | several agents, each with a narrower job |
| **supervisor** | the component that decides which specialist handles the work |
| **specialist** | an agent with a **restricted** tool set and its own step budget |
| **dispatch** | handing work to a specialist |
| **step budget** | how many steps that specialist is allowed |

| Specialist | Tools | Budget | Can write? |
|---|---|---|---|
| `researcher` | `web_search` | 2 | no |
| `analyst` | `query_tickets`, `calculator` | 3 | no |
| `scribe` | `save_report` | 1 | **yes, approval-gated** |

**Why this is better than one agent with four tools.** With one agent, "can this run write
to disk?" depends on what the model decides at step five — you cannot know until it
happens. With specialists it is answered by **which specialist was dispatched**: decidable
*before* execution, and visible in the plan the UI renders.

> A specialist that can reach every tool is not a specialist — it is the single agent with
> a label on it. The restriction is the point.

**Two design decisions worth knowing:**

- **Budgets are per-specialist, not shared.** A shared pool lets one specialist consume
  everything and starve the others — the classic multi-agent failure.
- **`DISPATCH_ORDER` forces readers before the writer.** A report written before anything
  was read is the real failure mode, and ordering prevents it more cheaply than detecting
  it afterwards.

---

## MCP

| Word | Means |
|---|---|
| **MCP** | Model Context Protocol — a standard way to expose tools so any compatible client can call them |
| **MCP server** | a process that offers tools over that protocol. Here: `mcp_server.py` |

The same four tools are exposed over MCP, so they are defined once and are not locked to
this server. If a client already runs an MCP host, the tools plug in without a rewrite.

---

## Streaming and the client contract

| Word | Means |
|---|---|
| **SSE** | Server-Sent Events — streaming events to the browser or app over HTTP |
| **event** | one message in that stream: `plan`, `thinking`, `tool_call`, `citations` |
| **control frame** | an out-of-band message: approval request, done, error |
| **wire format / wire dict** | the exact JSON shape sent over the network |
| **contract test** | a test that checks the two sides agree on that shape |

The state is **flat wire dicts rather than nested model objects**, because the same
structures go straight to the Flutter client. One representation, no mapping layer.

**Why the contract test is written in Dart:** the consumer is Dart. Asserting the shape in
Python only checks what you *believe* you emit. The test replays captured SSE fixtures and
decodes them into `AgentEvent` from the real published `agent_kit` package — so if an event
field changes, you find out before an adopter does.

---

## The planner

| Word | Means |
|---|---|
| **heuristic planner** | rule-based, keyword-routed. **Deterministic** — same input, same plan |
| **LLM planner** | an actual model decides the plan |
| **deterministic** | same input always gives the same output |

```python
planner: Literal["heuristic", "llm"] = "heuristic"
```

Both exist — it is a flag, not a ceiling. Heuristic is the default because determinism is
what makes the test suite assertable and lets the whole repo run with **no API key, no
network and no Docker.** Anyone can clone it and `make test` works.

And the planner is one node out of four. The graph, guards, approval gate, specialists and
MCP server do not depend on who wrote the plan.

---

# Diagrams

## The graph

```
POST /runs
    |
    v
+-------------------------------------------+
|  PLAN                                     |
|  heuristic | llm  ->  PlanStep[] +        |
|                       Action[]            |
|  emits: plan, thinking                    |
+--------------------+----------------------+
                     v
+-------------------------------------------+
|  ACT                                      |
|  resolve args (late binding)              |
|                                           |
|  write tool?  --YES-->  interrupt()       |
|                         |                 |
|                    CHECKPOINT state       |
|                    HTTP request ENDS      |
|                         |                 |
|                    ... human decides ...  |
|                         |                 |
|                    approve -> RESUME      |
|                    reject  -> halt        |
|  emits: tool_call (pending -> ok/error)   |
+--------------------+----------------------+
                     v
+-------------------------------------------+
|  OBSERVE   fold result into typed state   |
+--------------------+----------------------+
                     v
+-------------------------------------------+
|  REFLECT   done? max_steps reached?       |
+----+-------------------------+------------+
     |                         |
   not done                  done
     |                         v
     +--> back to ACT       ANSWER
```

## Supervisor mode

```
                    SUPERVISOR
                         |
       dispatch in order: readers before writer
                         |
     +-------------------+-------------------+
     v                   v                   v
+----------+       +-----------+       +-----------+
|RESEARCHER|       |  ANALYST  |       |  SCRIBE   |
|          |       |           |       |           |
|web_search|       |query_     |       |save_report|
|          |       |tickets    |       |           |
|          |       |calculator |       |  WRITES   |
|          |       |           |       |           |
|2 steps   |       |3 steps    |       |1 step     |
|read only |       |read only  |       |APPROVAL   |
+----------+       +-----------+       +-----------+

"Can this run write to disk?"
  one agent, 4 tools  -> unknown until step 5
  specialists         -> was the scribe dispatched? Decidable BEFORE running.
```

## Why a graph, not a loop

```
WHILE LOOP                        GRAPH

state lives in                    state is a typed dict
the Python stack                  (JSON-serialisable)
      |                                  |
      v                                  v
to pause you must                 checkpoint it,
hold the function                 END the request,
and the connection                reload later
open for minutes                         |
      |                                  v
      v                           resume on ANY worker
process restarts
= everything lost

"You cannot save a Python stack and reload it tomorrow."
```

## Tool failure path

```
          tool called (10s timeout)
                   |
              does it fail?
                   |
         +---------+---------+
         |                   |
     TRANSIENT           PERMANENT
   (timeout, net)    (ValueError, TypeError,
         |            KeyError, ValidationError)
    retry x2                 |
    0.25s backoff            |
         |                   |
     still fails?            |
         +---------+---------+
                   v
       ToolOutcome(ok=False, error, attempts)
                   |
                   v
       tool_call event -> state=error (card shows reason)
                   |
                   v
       observe() -> failure INTO state
                   |
                   v
       reflect() -> model knows, can adapt
                   (and the step budget still counts)
```

---

## The things that fail silently

| Where | The mistake | What it costs |
|---|---|---|
| Loop design | pausing by holding a connection open | a load-balancer timeout, and total loss on restart |
| Retries | retrying a permanent error | three identical failures, budget burned, real problem hidden |
| Specialists | one agent holding every tool | write capability becomes unknowable before the run |
| Budgets | one shared step pool | one specialist starves the others |
| Ordering | dispatching the writer first | a report written before anything was read |
| Contract | asserting the wire format only in Python | the client breaks and you find out from an adopter |
