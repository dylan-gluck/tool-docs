# pytest - Testing Framework for Python

A powerful testing framework that makes it easy to write small tests and scales to support complex functional testing.

## Common Use Cases

- Run all tests in a directory or file
- Execute specific tests by name or marker
- Run tests in parallel for faster execution
- Generate coverage reports and test results
- Debug failing tests with verbose output and fixtures
- Organize tests with fixtures, markers, and parametrization

## Essential Flags

- `-v, --verbose` - Show detailed test execution output with test names and results
- `-s, --capture=no` - Disable output capturing to see print statements and logs
- `-x, --exitfirst` - Stop execution after first test failure
- `-k EXPRESSION` - Run tests matching the given expression (name pattern)
- `-m MARKER` - Run tests marked with the specified marker (e.g., `pytest -m unit`)
- `--pdb` - Drop into debugger on failures for interactive debugging
- `-n NUM` - Run tests in parallel using pytest-xdist plugin (requires installation)
- `--cov=PATH` - Generate coverage report for the specified module/path
- `-q, --quiet` - Minimize output, show only test results and summary
- `--lf` - Run only the last failed tests (useful for iterative fixing)

## Practical Examples

**Run all tests in a directory:**
```bash
pytest tests/
```

**Run a specific test file:**
```bash
pytest tests/test_models.py
```

**Run a specific test function:**
```bash
pytest tests/test_models.py::test_user_creation
```

**Run tests matching a name pattern:**
```bash
pytest -k "test_user" tests/
```

**Run tests with verbose output and see print statements:**
```bash
pytest -vs tests/
```

**Stop on first failure and drop into debugger:**
```bash
pytest -x --pdb tests/
```

**Run tests in parallel (4 workers):**
```bash
pytest -n 4 tests/
```

**Generate coverage report:**
```bash
pytest --cov=myapp tests/
```

## Important Notes

- pytest discovers test files matching `test_*.py` or `*_test.py` by default
- Test functions must start with `test_` to be discovered automatically
- Use fixtures for setup/teardown and dependency injection (define in `conftest.py`)
- Markers organize tests logically (define in `pytest.ini`); common ones are `@pytest.mark.unit`, `@pytest.mark.integration`, `@pytest.mark.skip`
- The `--pdb` flag is invaluable for interactive debugging but should not be used in CI/CD pipelines
- Install optional plugins with pip: `pytest-xdist` (parallel), `pytest-cov` (coverage), `pytest-mock` (mocking)
