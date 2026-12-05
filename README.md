
# Heron – Phishing Email Triage

Heron is a Python application that analyses email messages and assigns a phishing risk score.

Based on the score, each email is classified as benign, suspicious or phishing.

## Usage

Run Heron from the project root directory.

### Analyse a folder

To analyse all `.eml` files in a folder:

```bash
PYTHONPATH=src python3 -m heron data/samples
```

### Analyse a single email

To analyse one `.eml` file:

```bash
PYTHONPATH=src python3 -m heron data/samples/prize-scam.eml
```

### JSON output

Use the `--json` option to display the results in JSON format:

```bash
PYTHONPATH=src python3 -m heron data/samples/prize-scam.eml --json
```

### Help

To display the available command-line arguments and options:

```bash
PYTHONPATH=src python3 -m heron --help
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
