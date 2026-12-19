# Research and Development

This document records the research, technical decisions,
experimental findings and lessons learned throughout the
development of AI-Firewall.

---

## v0.1.0 — Keyword-Based Detection

### Research Question

Can potentially harmful prompts be identified using a
predefined collection of suspicious words and phrases?

### Background

Prompt injection occurs when untrusted instructions influence
the intended behaviour of an LLM-based application [1].

One possible starting point is rule-based filtering, where
incoming prompts are inspected for predefined textual patterns.

### Initial Approach

The first implementation will use simple substring matching.

Each incoming prompt will be compared against a collection
of predefined suspicious phrases. A matching phrase will
cause the prompt to be flagged.

This approach requires no training data or external AI model
and provides an interpretable baseline for future comparisons.

### Anticipated Limitations

- Lack of contextual understanding
- Dependence on predefined vocabulary
- Sensitivity to text representation
- Incorrect classification of legitimate prompts
- Failure to identify unfamiliar suspicious patterns

### Evaluation

The implementation will be evaluated using labelled prompts
and the following classification outcomes:

- True Positives
- True Negatives
- False Positives
- False Negatives

The evaluation will draw on the broader benchmarking approach
discussed by Liu et al. [2].

### Experimental Findings

Pending implementation and testing.

### References

[1] OWASP. LLM Prompt Injection Prevention Cheat Sheet.
[Documentation](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)

[2] Liu et al. Formalizing and Benchmarking Prompt Injection
Attacks and Defenses, 2023.
[Research Paper](https://arxiv.org/abs/2310.12815)