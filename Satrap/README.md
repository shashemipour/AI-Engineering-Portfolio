# Satrap

## Governed Enterprise AI Orchestration

Satrap is an independent engineering prototype exploring secure, controlled and auditable enterprise AI workflows.

## Architecture

```mermaid
flowchart TD
    A[User Request] --> B[Orchestration Layer]
    B --> C[LLM]
    C --> D[Tool Selection]
    D --> E[Authorisation and Validation]
    E --> F[Tool Execution]
    F --> G[Evidence Validation]
    G --> H[Human Review]
    H --> I[Final Response]
    E --> J[Audit Log]
    F --> J
```

## Security Controls

- Independent action and resource authorisation
- Structured tool validation
- Prompt-injection screening
- Evidence-grounding checks
- Mandatory human review
- Security audit logging

## Technology Stack

- Python
- FastAPI
- React
- Qwen3
- Ollama
- REST APIs
- Playwright
- Pytest

## Evaluation Results

| Evaluation | Result |
|---|---:|
| Automated tests | 160 |
| Synthetic benchmark cases | 10/10 |
| Adversarial acceptance criteria | 11/11 |

## Project Status

Independent engineering prototype evaluated in controlled, synthetic environments. Further security hardening and validation would be required before production deployment.

The architecture diagram represents a simplified conceptual overview.
