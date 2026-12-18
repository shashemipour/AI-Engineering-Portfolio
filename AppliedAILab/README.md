# AppliedAILab

## Agentic AI & Model Context Protocol

AppliedAILab is an independent engineering environment
for exploring AI agent orchestration, local model
inference, dynamic tool discovery and evidence-based
decision-making.

## Conceptual Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Agent Orchestrator]
    B --> C[Local LLM]
    B --> D[MCP Client]
    D --> E[Tool Discovery]
    E --> F[Available MCP Tools]
    C --> G[Tool Selection]
    G --> H[Tool Execution]
    F --> H
    H --> I[Evidence Validation]
    I --> J[Final Response]
```

## Engineering Capabilities

- Local LLM inference
- Dynamic MCP tool discovery
- Tool schema adaptation
- Agent-driven tool selection
- Tool execution and response handling
- Evidence-grounded response generation
- Synthetic evaluation and failure analysis

## Technology Stack

- Python
- Asynchronous Python
- Model Context Protocol
- Qwen3
- Local inference
- REST APIs
- Pytest

## Research Objectives

- Compare deterministic and agentic workflows
- Investigate tool-selection behaviour
- Identify grounding failures
- Explore agent permissions and trust boundaries
- Evaluate agent reliability

## Project Status

Independent experimental engineering environment.

Designed for research, learning and controlled evaluation,
rather than production deployment.
