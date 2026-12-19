<div align="center">

# AI-Firewall

A research-driven project exploring how to build a firewall for Large Language Models (LLMs) from scratch.

> **Status:** Under Development | **Stage:** Research & Design

</div>

---

## About

AI-Firewall is an experimental security layer designed to inspect interactions between users and AI models, identify potentially harmful instructions and reduce unintended model behaviour.

The project begins with simple detection techniques and progressively evolves as their limitations are discovered through research and experimentation.

---

## Why This Project?

How can we identify harmful instructions within a seemingly legitimate user prompt?

This project explores that question by building an AI firewall from the ground up, understanding why individual approaches succeed or fail, and improving them through successive iterations.

---

## Development Approach

Each iteration follows a simple process:

1. **Research** — Understand the problem and existing approaches.
2. **Design** — Develop a possible solution.
3. **Implement** — Translate the proposed logic into code.
4. **Evaluate** — Test its effectiveness and identify limitations.
5. **Improve** — Use experimental findings to guide the next iteration.

---

## Current Focus

### v0.1.0 — Keyword-Based Detection

Establish a simple rule-based detection mechanism to identify potentially suspicious prompts using predefined keywords.

This will serve as the baseline for evaluating future approaches.

---

## Documentation

| Document                                       | Description                                               |
| :--------------------------------------------- | :-------------------------------------------------------- |
| [Problem Statement](docs/problem-statement.md) | The problem, its significance and research goals          |
| [Research](docs/research.md)                   | Research findings, experiments, learnings and citations   |
| [Architecture](docs/architecture.md)           | System design and architectural evolution across versions |

---

## Technology Stack

- Python

Additional technologies will be introduced as the project evolves.

---

## Disclaimer

> AI-Firewall is a research prototype developed for educational and defensive security purposes. It has not been validated for production use.

---

## License

This project is licensed under the [MIT License](LICENSE).