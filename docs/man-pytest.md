# pytest

Python testing framework for writing and running tests with fixtures, assertions, and plugins.

## Common Use Cases

- Run all tests in the current directory: `pytest`
- Run specific test file: `pytest test_file.py`
- Run tests matching a pattern: `pytest -k 'test_pattern'`
- Run tests with specific markers: `pytest -m 'marker_name'`
- Debug failed tests interactively: `pytest --pdb`

## Essential Flags

| Flag | Description |
|------|-------------|
| `-k EXPRESSION` | Run tests matching substring expression (case-insensitive). Example: `-k 'test_method or test_other'` |
| `-m MARKEXPR` | Run tests matching mark expression. Example: `-m 'mark1 and not mark2'` |
| `-x, --exitfirst` | Exit instantly on first error or failed test |
| `--maxfail=num` | Exit after first N failures or errors |
| `-v, --verbose` | Increase verbosity level for output |
| `-q, --quiet` | Decrease verbosity level |
| `--tb=style` | Traceback print mode: auto/long/short/line/native/no |
| `-s` | Shortcut for `--capture=no` to show print statements |
| `--lf, --last-failed` | Rerun only tests that failed in last run |
| `--ff, --failed-first` | Run all tests but run last failures first |
| `--pdb` | Start interactive Python debugger on errors |
| `--collect-only, --co` | Collect tests without executing them |
| `--fixtures` | Show available fixtures sorted by plugin |
| `--markers` | Show all available markers |
| `--durations=N` | Show N slowest setup/test durations |

## Practical Examples

```bash
# Run all tests with verbose output
pytest -v

# Run single test file
pytest tests/test_module.py

# Run tests matching expression
pytest -k 'test_user' tests/

# Stop on first failure
pytest -x

# Stop after 3 failures
pytest --maxfail=3

# Run with output capture disabled (see print statements)
pytest -s tests/

# Run last failed tests
pytest --lf

# Start debugger on failure
pytest --pdb

# Show available fixtures
pytest --fixtures

# Collect tests without running
pytest --collect-only tests/
```

## Important Notes

- Tests are discovered using patterns: files matching `test_*.py` or `*_test.py`, functions/methods prefixed with `test_`
- Configuration files searched in order: `pytest.ini`, `tox.ini`, `setup.cfg`, `pyproject.toml`
- Use `-W` flag to control Python warnings behavior
- Environment variable `PYTEST_ADDOPTS` adds extra command line options
- Environment variable `PYTEST_PLUGINS` specifies comma-separated plugins to load
- Fixtures with leading underscore only shown with `-v` flag
- `--strict-markers` enforces markers to be registered in config file
