# Agentic AI: Study Notes

## 1. What Is Agentic AI?

**Agentic AI** refers to AI systems that can **pursue a goal autonomously**: they plan, decide, use tools, take actions in the world, observe the results and adjust, with limited human step-by-step guidance.

A normal chatbot answers one prompt at a time. An **agent** is given an objective ("book the cheapest flight and add it to my calendar", "find and fix this bug") and works through multiple steps to get there.

**Simple contrast:**

| Traditional LLM chat | Agentic AI |
|---|---|
| One question, one answer | A goal, many steps |
| Only generates text | Calls tools and takes actions |
| No memory of progress | Tracks state and plans |
| Human drives each step | Agent decides next steps in a loop |

---

## 2. Key Terms

- **LLM:** the "brain" that reasons and generates text or decisions.
- **Agent:** an LLM wrapped in a loop with tools, memory and instructions.
- **Agentic system / workflow:** one or more agents (plus code) orchestrated to complete a task.
- **Tool:** a function the agent can call (search, database query, code execution, API, browser).
- **Environment:** whatever the agent acts on (files, web, apps, systems).
- **Autonomy:** how much the agent decides without human approval.
- **Orchestration:** the logic that coordinates steps, agents and tools.

---

## 3. Core Components of an Agent

```
              ┌──────────────────────────────┐
  Goal  ───►  │  LLM (reasoning / planning)  │
              └──────────────┬───────────────┘
                             │
        ┌────────────┬───────┴───────┬─────────────┐
        ▼            ▼               ▼             ▼
     Tools        Memory         Planning      Guardrails
  (APIs, code,  (short & long   (break goal   (permissions,
   search...)      term)         into steps)    validation)
        │
        ▼
   Environment ──► Observation ──► back to LLM (loop)
```

1. **Model (LLM):** understands the goal, reasons, chooses actions.
2. **Instructions / system prompt:** role, rules, constraints, style.
3. **Tools:** let the agent do things beyond text (search the web, query a DB, send email, run code).
4. **Memory:**
   - *Short-term:* the current conversation and working context.
   - *Long-term:* stored facts, preferences and past results (vector DB, files, key-value stores).
5. **Planning:** decomposing a big goal into smaller steps and re-planning when things change.
6. **Feedback loop:** observe results, check errors, retry or change approach.
7. **Guardrails:** limits and checks on what the agent may do.

---

## 4. The Agent Loop

The basic pattern behind most agents:

```
1. Receive goal
2. Think / plan   → decide next action
3. Act            → call a tool
4. Observe        → read the result
5. Reflect        → did it work? what next?
6. Repeat until done (or stopped / escalated)
```

### ReAct (Reason + Act)
A popular pattern where the model alternates between **reasoning** ("I need the user's order status") and **acting** (call `get_order(id)`), then reads the observation and continues.

---

## 5. Common Agentic Patterns

| Pattern | Idea | Example |
|---|---|---|
| **Prompt chaining** | Fixed sequence of LLM calls, each feeding the next | Draft → critique → rewrite |
| **Routing** | Classify the input, send it to the right handler | Support ticket → billing, tech or sales flow |
| **Parallelization** | Run independent subtasks at the same time, then combine | Review a document from several angles at once |
| **Orchestrator-workers** | A lead agent breaks down the task and delegates to worker agents | Coding agent edits multiple files |
| **Evaluator-optimizer (reflection)** | One step produces, another critiques, loop until good | Write code, test it, fix it |
| **Plan-and-execute** | Make a full plan first, then carry it out step by step | Research report |
| **Multi-agent collaboration** | Specialized agents (researcher, coder, reviewer) cooperate | Software team simulation |
| **Human-in-the-loop** | Agent pauses for approval on risky steps | Approve before sending payment |

**Workflows vs agents (useful distinction):**
- **Workflow:** the path is predefined in code; the LLM fills in steps. Predictable, cheaper.
- **Agent:** the LLM decides the path dynamically. Flexible, but less predictable and costlier.
- Rule of thumb: **start simple.** Use the simplest approach (single prompt → workflow → agent) that solves the problem.

---

## 6. Tools and Function Calling

- The model is told which tools exist (name, description, input schema).
- It outputs a structured request such as `{"tool": "search_flights", "args": {...}}`.
- Your code **executes** the tool and returns the result to the model.
- The model uses the result to decide the next step.

**Good tool design:**
- Clear names and descriptions
- Narrow, well-defined inputs
- Helpful error messages
- Return concise, relevant output
- Least privilege (read-only where possible)

### Model Context Protocol (MCP)
An open standard for connecting AI applications to tools and data sources in a uniform way. Instead of writing a custom integration for every tool, an app can connect to **MCP servers** that expose tools, resources and prompts. This makes agents easier to extend and tools reusable across apps.

### Agent-to-Agent (A2A)
Emerging protocols for different agents to discover and communicate with each other.

---

## 7. Memory in Detail

| Type | What it holds | Typical implementation |
|---|---|---|
| **Working / short-term** | Current task context | The model's context window |
| **Episodic** | Past interactions and outcomes | Logs, summaries, databases |
| **Semantic** | Facts and knowledge | Vector databases, knowledge bases |
| **Procedural** | How to do things | Prompts, skills, saved workflows |

**RAG (Retrieval-Augmented Generation):** the agent retrieves relevant documents from an external store and puts them into the prompt, grounding answers in real data and reducing hallucinations. Agentic RAG lets the agent decide *when* and *what* to retrieve, and re-query if the results are poor.

**Context management** is a core skill: long tasks can overflow the context window, so agents summarize, prune and store notes externally.

---

## 8. Planning and Reasoning

- **Task decomposition:** split a large goal into subtasks.
- **Reasoning models:** models trained to "think" through problems before answering improve planning quality.
- **Re-planning:** change course when a step fails or new info appears.
- **Reflection / self-critique:** review and improve own output.
- **Verification:** run tests, check against sources, validate outputs.

---

## 9. Popular Frameworks and Tools

| Category | Examples |
|---|---|
| Agent frameworks / SDKs | LangGraph, LangChain, LlamaIndex, CrewAI, AutoGen, OpenAI Agents SDK, Claude Agent SDK, Google ADK, Semantic Kernel |
| Tool connectivity | Model Context Protocol (MCP) servers |
| Vector stores | Pinecone, Weaviate, Chroma, pgvector, FAISS |
| Observability / tracing | LangSmith, Langfuse, Arize, OpenTelemetry |
| Evaluation | Custom eval sets, LLM-as-judge, tools like Braintrust, Promptfoo |
| Coding agents | Claude Code, GitHub Copilot agent mode, Cursor, Devin-style agents |
| Browser / computer-use agents | Agents that operate browsers or desktops via screenshots and actions |

Many teams also build agents directly with the model provider's API and plain code, which is often simpler and easier to debug than a heavy framework.

---

## 10. Example: A Minimal Agent Loop in Python

```python
import json

def get_weather(city: str) -> str:
    # Pretend API call
    return f"Sunny, 28C in {city}"

TOOLS = {"get_weather": get_weather}

def run_agent(llm, goal, max_steps=8):
    messages = [
        {"role": "system", "content": "You are a helpful agent. Use tools when needed."},
        {"role": "user", "content": goal},
    ]
    for _ in range(max_steps):                  # always cap the loop
        reply = llm(messages, tools=list(TOOLS)) # model decides: answer or call a tool

        if reply.get("tool_call"):
            name = reply["tool_call"]["name"]
            args = reply["tool_call"]["args"]
            result = TOOLS[name](**args)         # act
            messages.append({"role": "tool", "name": name, "content": json.dumps(result)})  # observe
        else:
            return reply["content"]              # final answer

    return "Stopped: step limit reached."
```

Key ideas: the loop, tool execution, feeding observations back, and a **step limit** as a safety net.

---

## 11. Real-World Use Cases

| Domain | What agents do |
|---|---|
| **Software engineering** | Read a codebase, write and test changes, open pull requests, triage bugs |
| **Customer support** | Look up orders, issue refunds within policy, escalate complex cases |
| **Research / analysis** | Search, read sources, synthesize reports with citations |
| **Data analysis** | Query databases, run code, build charts and summaries |
| **IT / DevOps** | Investigate alerts, run diagnostics, propose or apply fixes |
| **Sales and marketing** | Qualify leads, draft outreach, update the CRM |
| **Personal assistants** | Manage email, calendar, travel, shopping |
| **Finance / operations** | Reconcile records, process invoices, flag anomalies |
| **Healthcare admin** | Prior authorization paperwork, scheduling, documentation |

---

## 12. Benefits

- Automates multi-step, tedious knowledge work
- Works across many tools and systems
- Operates continuously and scales cheaply
- Handles ambiguity better than rigid scripts
- Frees people for judgment and creative tasks

---

## 13. Risks and Challenges

| Risk | Description | Mitigation |
|---|---|---|
| **Hallucination** | Confident but wrong outputs or tool arguments | Grounding (RAG), verification steps, validation |
| **Compounding errors** | A small early mistake propagates through many steps | Checkpoints, tests, reflection |
| **Prompt injection** | Malicious text in web pages, emails or files hijacks the agent's instructions | Treat tool output as untrusted data, isolate, filter, least privilege |
| **Over-permissioned actions** | Agent can delete data, spend money, send messages | Least privilege, approvals for risky actions, sandboxing |
| **Unpredictability** | Same task, different paths | Constrain workflows, set budgets, add evals |
| **Cost and latency** | Many LLM calls add up | Step limits, caching, smaller models for easy steps |
| **Infinite loops** | Agent keeps retrying | Max steps, timeouts, loop detection |
| **Security and privacy** | Sensitive data exposure | Access control, data masking, audit logs |
| **Accountability** | Who is responsible for an agent's action? | Logging, human oversight, clear ownership |
| **Evaluation difficulty** | Hard to test open-ended behavior | Scenario-based evals, tracing, regression suites |

---

## 14. Safety, Guardrails and Human Oversight

- **Least privilege:** give only the tools and permissions needed.
- **Human-in-the-loop:** require confirmation for irreversible or high-impact actions (payments, deletions, external emails).
- **Sandboxing:** run code and browsing in isolated environments.
- **Input and output validation:** schemas, content filters, policy checks.
- **Budgets and limits:** max steps, max spend, timeouts.
- **Audit trail:** log every thought, tool call and result for review.
- **Treat external content as data, not instructions** (defense against prompt injection).
- **Kill switch:** ability to stop an agent immediately.

---

## 15. Evaluating Agents

- **Task success rate:** did it achieve the goal?
- **Step efficiency:** number of steps and tool calls used.
- **Cost and latency:** tokens and time per task.
- **Correctness of tool use:** right tool, right arguments.
- **Safety violations:** actions outside policy.
- **Robustness:** behavior on edge cases and adversarial inputs.
- **Human preference / LLM-as-judge** for open-ended quality.

Build an **eval set** of realistic tasks early, trace every run, and re-run evals whenever you change prompts, tools or models.

---

## 16. Best Practices

1. **Start simple;** add autonomy only when needed.
2. Define the goal, constraints and "done" criteria clearly.
3. Give the agent **well-designed tools** with clear descriptions.
4. Keep context lean; summarize and store notes externally.
5. Use **structured outputs** and validate them.
6. Add **verification steps** (tests, checks, cross-references).
7. Cap steps, time and spend.
8. Require human approval for risky actions.
9. Log and trace everything for debugging.
10. Test with evals before and after every change.
11. Prefer specialized, narrow agents over one agent that does everything.
12. Plan for failure: retries, fallbacks, escalation to a human.

---

## 17. Agentic AI vs Related Ideas

| Concept | Difference |
|---|---|
| **Chatbot** | Responds conversationally; typically does not act on systems |
| **RPA (Robotic Process Automation)** | Follows fixed scripted rules; brittle when the UI or data changes |
| **Generative AI (plain)** | Creates content (text, images, code) on request |
| **Traditional ML** | Predicts or classifies from data (see your Traditional ML notes); no goal-directed action loop |
| **Agentic AI** | Uses LLM reasoning plus tools to pursue goals through multi-step actions |

---

## 18. How It Connects to Your Other Notes

- **Traditional ML:** an agent can call ML models as tools (fraud scores, forecasts, recommendations).
- **Kafka:** event streams can trigger agents ("new support ticket", "alert fired") and carry their results onward to other services.
- **CI/CD:** agents can run in pipelines (automated code review, test triage, release notes), and agent apps themselves need pipelines, evals and monitoring before deploy.
- **Agile:** teams iterate on agents in small increments, measuring with evals each sprint.

---

## 19. Future Directions

- Longer-running, more autonomous agents
- Better reasoning, planning and memory
- Standard protocols (MCP, agent-to-agent) for interoperability
- Computer-use and browser agents becoming more reliable
- Multi-agent systems with specialized roles
- Stronger evaluation, safety and governance frameworks

---

## 20. One-Paragraph Summary

Agentic AI is about AI systems that do not just answer but act: given a goal, an LLM-powered agent plans steps, calls tools, observes the results, remembers context and adapts until the task is done. Its power comes from the loop of reasoning, acting and reflecting, combined with good tools and memory. Because autonomy brings risks such as errors, prompt injection and unintended actions, effective agentic systems start simple, limit permissions, keep humans in the loop for important decisions, and are measured with careful evaluations.

---

## 21. Revision Questions

1. How is an agent different from a standard chatbot?
2. Name the main components of an agent.
3. Describe the ReAct loop.
4. What is the difference between a workflow and an agent?
5. What is function/tool calling and how does it work?
6. What is MCP and why does it matter?
7. Explain short-term vs long-term memory in agents.
8. What is RAG, and how does agentic RAG differ?
9. What is prompt injection and how can you reduce the risk?
10. List four guardrails for a safe agent.
11. How would you evaluate an agent?
12. Give three real-world agent use cases and the tools each would need.
