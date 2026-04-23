# Python Testing Rules

This document outlines the specific rules and practices for unit and integration tests in Python.

## Pytest Configuration

- Use `pytest` as the primary test runner.
- Configure `pytest` with appropriate options (e.g., `-v`, `--tb=short`).
- Store project-wide fixtures in `conftest.py` files.

## Unit Tests

- **Focus**: Test individual functions, classes, and methods in isolation.
- **Independence**: Each unit test should be independent of others.
- **Mocking**: Use `unittest.mock` (or `pytest-mock`) to isolate units from external dependencies (DB, APIs, file system).
- **Organization**: Place unit tests alongside the code they test (e.g., `tests/unit/`) or within a `tests` folder in each feature directory.

## Integration Tests

- **Focus**: Test how different parts of the application work together.
- **Endpoints**: Include tests that verify API endpoints (using `httpx` or `requests` if applicable).
- **Environment**: Ensure the test environment is correctly set up (e.g., test database).
- **State Management**: Properly set up and tear down any external state needed for the test.

## Assertions and Feedback

- Use descriptive assertions that provide clear failure messages.
- Avoid multiple assertions in a single test when testing different behaviors.
- Prefer explicit over implicit: clearly define expected outcomes.

## Naming Conventions

- Test files should be named `test_*.py` or `*_test.py`.
- Test functions should start with `test_`.
- Use descriptive names for test functions (e.g., `test_calculate_total_with_empty_cart`).
