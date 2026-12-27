# Contributing

Please open an issue before large changes. Add tests for behavioural changes, preserve animal-level grouping, and do not report synthetic outputs as experimental evidence.

## Development setup

With Python 3.11 or newer, install the development extras and run the tests from the repository root:

```bash
pip install -e ".[dev]"
pytest
```

Where `make` is available, `make test` runs the test suite and `make demo` runs the synthetic demonstration.

The development extras include pre-commit. Run `pre-commit install` once to apply the Ruff lint and format hooks on each commit.
