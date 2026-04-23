# Python Architecture Guidelines

This document describes the architectural principles for feature-based Python applications.

## Feature-Based Organization

- Organize code into "features" or "modules" rather than generic folders like `models`, `views`, or `controllers`.
- Each feature directory should contain all necessary components (logic, tests, models).
- Example structure:
  ```
  src/
    features/
      auth/
        auth_service.py
        auth_models.py
        tests/
          test_auth_service.py
      users/
        user_service.py
        user_models.py
        tests/
          test_user_service.py
  ```

## Thin Entry Point (Program.cs Style)

- Keep the main entry point (e.g., `main.py`, `app.py`) as thin as possible.
- Avoid placing business logic or complex configurations in the entry point.
- Use it primarily for:
    - Setting up the application (DI, routes, logging).
    - Handling command-line arguments.
    - Starting the application.

## Modularity and Composition

- Favor small, focused functions and classes.
- Use dependency injection where possible for easier testing and modularity.
- Avoid global state; pass objects explicitly between layers.

## Standards and Tooling

- Follow PEP 8 for formatting and naming conventions.
- Use type hints for all public functions to improve clarity and catch errors early.
- Include docstrings for all modules, classes, and public methods.
- Use `ruff` and `black` for linting and formatting.
