# Problem Statement

## The Problem

Large Language Models (LLMs) are designed to understand and
respond to natural language. However, this ability also makes
them susceptible to malicious instructions that can influence
their intended behaviour, bypass restrictions or expose
sensitive information.

A request may appear completely valid to a traditional network
firewall while containing harmful instructions for an AI model.

How can we distinguish legitimate user interactions from
potentially harmful ones before they affect the AI system?

## Proposed Solution

Develop an AI Firewall that acts as an intermediate security
layer between users and AI models, inspecting incoming prompts
and outgoing responses to identify potential threats.

Development will begin with the simplest possible detection
techniques and progressively evolve based on their observed
limitations and experimental results.

## Research Goal

To understand how an AI Firewall works by building one from
scratch, evaluating different detection techniques and exploring
how security can be improved while minimizing false positives,
processing overhead and disruption to legitimate users.