# System Architecture

This document shows how AI-Firewall is designed and how its architecture evolves with each version.

Each version includes a visual representation of the system, its working mechanism and the reasoning behind its design.

---

## v0.1.0 — Keyword-Based Detection

> **Status:** Proposed

### Architecture

```mermaid
flowchart TD
    A[User Prompt] --> B[Keyword Matcher]
    K[(Predefined Keywords)] --> B
    B --> C{Keyword Found?}
    C -->|Yes| D[Flag Prompt]
    C -->|No| E[Allow Prompt]
```

### How It Works

The firewall receives a user prompt and checks it against a predefined list of suspicious keywords.

* **Flag:** If a matching keyword is found, the prompt is marked as potentially suspicious.
* **Allow:** If no matching keyword is found, the prompt passes the inspection.

This version relies entirely on predefined rules and does not understand the meaning or context of the prompt.

### Why This Architecture?

Keyword matching is one of the simplest approaches to text inspection. It provides a starting point for understanding how a firewall makes decisions and establishes a baseline for evaluating future improvements.

---