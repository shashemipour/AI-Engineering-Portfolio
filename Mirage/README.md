# Mirage

## LLM API Honeypot & AI Security Research

Mirage is an independent security research prototype designed to explore deception techniques, prompt injection and suspicious interactions with LLM APIs.

## Architecture

```mermaid
flowchart LR
    A[Simulated Client] --> B[LLM API Honeypot]
    B --> C[Request Analysis]
    C --> D[Threat Indicators]
    C --> E[SQLite Logging]
    E --> F[Investigation Dashboard]
    B --> G[Simulated API Response]
```

## Capabilities

- Emulated LLM API endpoints
- Request and payload logging
- Rule-based threat indicators
- Prompt-injection experiments
- Investigative review dashboard

## Technology Stack

- Python
- FastAPI
- SQLite
- REST APIs

## Project Status

Experimental research prototype evaluated using synthetic attack traffic rather than live attacker captures.

Not intended for production deployment without additional security hardening.
