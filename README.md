<<<<<<< HEAD
# heron: triage suspicious e-mails
=======
# heron, a phishing triage tool
>>>>>>> ae659a22f51acb37b6110f2d322aea4e6397e43e

Heron is a Python application that analyses email messages and assigns a phishing risk score.

Based on the score, each email is classified as benign, suspicious or phishing.

## Installation

Install Heron and its development tools using uv.

From the project root directory:

```bash
uv sync
```

## Usage

Run Heron from the project root directory.

### Analyse a folder

To analyse all `.eml` files in a folder:

```bash
uv run heron data/samples
```

### Analyse a single email

To analyse one `.eml` file:

```bash
uv run heron data/samples/prize-scam.eml
```

### JSON output

Use the `--json` option to display the results in JSON format:

```bash
uv run heron data/samples/prize-scam.eml --json
```

### Help

To display the available command-line arguments and options:

```bash
uv run heron --help
```

## Project structure

The application is organised into separate Python modules:

- `cli.py`: command-line interface and reporting.
- `parser.py`: email parsing.
- `features.py`: phishing indicators.
- `scorer.py`: score calculation and classification.
- `models.py`: data models and verdicts.

The source code is located in `src/heron/`.

Sample emails are available in `data/samples/`.

## Project status

Heron is organised as a Python package with a modular structure.
The project uses `pyproject.toml` and `uv.lock` to manage its configuration and dependencies.

The following tools improve code quality and maintainability:

- Ruff: linting and code formatting.
- Mypy: static type checking in strict mode.
- Pre-commit: automatic quality checks before each commit.
- Sphinx: automatic API documentation from Python docstrings.

## Documentation

To build the API documentation:

```bash
uv run sphinx-build -W docs docs/_build
```

Open `docs/_build/index.html` in a web browser to view the documentation.
