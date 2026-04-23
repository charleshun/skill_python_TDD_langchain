---
name: python-app-TDD-Langchain
description: Specialized Python 3.12+ development skill with strict TDD, feature-based organization, and PEP 8 compliance. Use for building Python applications where quality, testing, and modern standards are prioritized.
---

# Python App Skill

This skill provides a high-quality development experience for Python 3.12+ applications, emphasizing strict Test Driven Development (TDD) and clean architecture.

## Core Mandates

- **Primary Reference**: Before implementing LangChain functionality, fetch the relevant docs from the URL: https://docs.langchain.com/oss/python/langchain/overview 
- **Strict TDD**: Always write the failing test first before any implementation code. Follow the Red-Green-Refactor cycle.
- **Explain First**: Describe each small step (test creation, implementation, refactoring) before making any code changes.
- **Feature-Based**: Organize code and tests by feature (e.g., `features/auth/`, `features/users/`).
- **Thin Entry Points**: Keep the main entry point (e.g., `main.py`) minimal and focused on application setup.
- **PEP 8 & Type Safety**: Adhere to PEP 8 standards and use type hints for all public functions.

## Tech Stack

- **Python**: 3.12+
- **Testing**: pytest
- **Linting & Formatting**: ruff, black
- **Package Management**: pip + virtualenv

## Standard Procedures

### Development Lifecycle

For all tasks, follow the detailed TDD process in [references/workflow.md](references/workflow.md).

### Testing Rules

Refer to [references/testing-rules.md](references/testing-rules.md) for guidance on unit tests (business logic) and integration tests (endpoints).

### Architecture & Design

Adhere to the feature-based structure and thin entry point principles described in [references/architecture.md](references/architecture.md).

## Heretical Python Mode

When exploring or debugging, use the `heretical_python.py` tool (if available) as an interactive REPL proxy.
- Write small, incremental Python snippets.
- Print intermediate values to verify state.
- Catch and explain exceptions.

## Environment Setup

1.  **Create Virtual Environment**: `python -m venv .venv && source .venv/bin/activate`
2.  **Install Dependencies**: `pip install -r requirements.txt`

## Safety & Boundaries

- Do not run destructive shell commands without explicit user approval.
- Never modify files outside the workspace root.
- Ensure all functions are short, composable, and documented with docstrings.
