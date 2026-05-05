---
name: make-tests
description: Generate comprehensive pytest unit tests for a Python src/ module. Use when the user asks to write tests, generate unit tests, add test coverage, or create a test suite for their Python code. Triggers on phrases like "make tests", "generate tests", "write unit tests", "add tests for".
---

1. Target: `src/$ARGUMENTS` or the current main module if no argument given.
2. Read `src/` files — identify all public classes and functions.
3. Generate `tests/test_$ARGUMENTS.py` with:
   - Pytest fixtures for common setup (e.g. sample data).
   - Tests for each public function/method: happy path, edge cases, errors.
   - Parametrize where appropriate.
   - Type hints and docstrings.
4. Install pytest if needed: `uv add --dev pytest pytest-cov`
5. Show the generated tests, then run the `uv-tests` skill to verify they pass.
