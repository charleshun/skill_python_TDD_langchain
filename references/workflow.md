# Python TDD Workflow

This document outlines the strict Test Driven Development (TDD) workflow to be followed for all Python projects.

## The Red-Green-Refactor Loop

1.  **Red: Write a Failing Test**
    - Identify a small, incremental piece of functionality.
    - Write a test that covers this functionality *before* writing any implementation code.
    - Run the test and ensure it fails (the "Red" state).
    - Explain the failure and why it is expected.

2.  **Green: Write Minimal Code to Pass**
    - Write the absolute minimum implementation required to make the test pass.
    - Do not add "extra" features or "just-in-case" logic.
    - Run the test again and ensure it passes (the "Green" state).

3.  **Refactor: Clean and Improve**
    - Review the passing code and the test.
    - Clean up any duplication, improve naming, and ensure PEP 8 compliance.
    - Ensure all tests (new and old) still pass.
    - Explain each refactoring step.

## Incremental Steps

- Break down complex features into the smallest possible tasks.
- Commit or save your progress after each successful Green/Refactor phase.
- Never write more code than is necessary to pass the current failing test.

## Explanations

- Before every code change (writing a test or implementation), explain what you are about to do and why.
- Use the `heretical_python.py` tool (if available) for quick experimentation and to verify assumptions during the TDD process.
