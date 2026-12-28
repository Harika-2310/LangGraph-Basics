# LangGraph Basics

The 6 core building blocks of **LangGraph**—a framework for building stateful, controllable AI agent workflows as a graph—along with a short animated visual summary and a quick rule for choosing between LangChain agents and LangGraph.
<img width="420" height="420" alt="langgraph_basics" src="https://github.com/user-attachments/assets/a8275f83-26ac-4dda-a145-10eadc4ad4a8" />


> These are my learning notes as part of my AI Engineer path, not official documentation. LangGraph evolves quickly, so check the [official LangGraph docs](https://docs.langchain.com) for the latest syntax.

## What is LangGraph?

Most basic AI agents run inside a loop you can't easily inspect or steer. **LangGraph** lets you design that loop explicitly as a graph of shared state, functions (nodes), and connections (edges). It can mix deterministic steps with LLM-driven steps, and it works on its own—it doesn't require LangChain.

## The 6 building blocks

| # | Concept | What it does |
|---|---|---|
| 1 | **State** | One shared notebook that every step reads from and updates |
| 2 | **Nodes** | Individual steps—each node is a function that returns what changed |
| 3 | **Edges** | Connect the nodes and define the order they run |
| 4 | **Conditional edges** | A function that chooses the next step based on the current state |
| 5 | **Loops** | Cycles that let a workflow retry until the result meets your criteria |
| 6 | **Checkpoints** | Save progress after each step so you can pause for a human, recover from errors, and resume |


| Approach | Best when you want |
|---|---|
| **LangChain agents** | A fast start, good defaults, and a ready-made agent loop |
| **LangGraph** | Full control over flow, custom state and loops, or pause-and-resume workflows |

**Simple rule:** Start with LangChain agents for a quick build, and move to LangGraph when you need explicit control over state and flow.

## What to build first

- A **research agent** that searches, evaluates sources, and loops if it needs better info
- A **support bot** that routes questions conditionally based on topic
- An **approval workflow** that pauses at a checkpoint for human review before taking action


## Sources

- LangGraph documentation: https://docs.langchain.com

## Author

Harika Podakandla · [LinkedIn](https://www.linkedin.com/in/harika-podakandla2310) · [GitHub](https://github.com/Harika-2310)
