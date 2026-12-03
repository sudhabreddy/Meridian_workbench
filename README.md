
# Meridian Workbench

1. Add Python to PATH means telling Windows where Python is installed so you can run Python commands from any terminal, including VS Code.
      Open the Python installer.
      On the first installation screen, look near the bottom.
      Tick Add python.exe to PATH.
      Click Install Now.
      Wait for installation to complete.
2.  If you have already installed Python
      You can add it manually:
      1. Search Windows for Edit the system environment variables.
      2. Click Environment Variables.
      3. Under User variables, select Path.
      4. Click Edit → New.
      5. Add your Python installation directory and its Scripts directory. 

Meridian Workbench reads a batch of order cases and flags the ones that need attention: orders that are past their promised date and not yet closed. For each case it writes an evidence-backed result to `outputs/attention_report.json` and prints a summary of the flagged cases.

The attention decision is deterministic and made in Python. An AI model can be used to *interpret* the free-text notes attached to flagged cases, but it only suggests. It never decides whether a case needs attention.

## How it works

1. **Load settings** from `config/settings.toml`. Environment variables (or a `.env` file) can override them.
2. **Load inputs**: cases from `data/cases.csv` and case notes from `data/notes.json`.
3. **Apply the rules** to each case, as of the batch date:
   - `DELIVERED` or `CANCELLED`: not flagged (`CLOSED`).
   - Promised date before the batch date: flagged (`OVERDUE_NOT_CLOSED`), with the number of days overdue.
   - Otherwise: not flagged (`ON_TIME`).
4. **Build a result** per case with the status, dates, reason, days overdue, an evidence string, and the linked note ID. A flagged case that has a note is marked `needs_interpretation`.
5. **Write the report** to `outputs/attention_report.json` and print the flagged cases.

## Project structure

```
meridian_workbench/
├── config/
│   └── settings.toml           # Paths, batch date, AI mode
├── data/
│   ├── cases.csv               # case_id, order_id, order_status, promised_date
│   └── notes.json              # Free-text notes linked to cases
├── fixtures/
│   └── recorded_responses.json # Recorded AI suggestions, keyed by note ID
├── outputs/
│   └── attention_report.json   # Generated report
├── src/
│   └── meridian_workbench/
│       ├── __main__.py         # Entry point: python -m meridian_workbench
│       ├── pipeline.py         # Runs the report from start to finish
│       ├── config.py           # Loads settings and environment overrides
│       ├── loaders.py          # Reads cases.csv and notes.json
│       ├── rules.py            # Deterministic attention rules
│       ├── results.py          # Builds one result per case
│       └── ai_client.py        # The only module that talks to a model
├── tests/
├── pyproject.toml
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.14+
- Runtime dependency: `python-dotenv`
- Dev tools: `ruff`, `pytest`

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt` installs the project in editable mode with its dev extras (`-e .[dev]`). Dependencies are declared in `pyproject.toml`. Code changes in `src/` take effect without reinstalling.

## Configuration

`config/settings.toml`:

```toml
[paths]
data_dir = "data"
output_dir = "outputs"
fixtures_dir = "fixtures"

[rules]
batch_date = "2025-03-10"   # "Today" for the overdue calculation

[ai]
mode = "recorded"           # Only "recorded" is supported for now
```

These environment variables override the file. Set them in your shell or in a `.env` file in the project root:

| Variable              | Overrides          | Example      |
| --------------------- | ------------------ | ------------ |
| `MERIDIAN_BATCH_DATE` | `rules.batch_date` | `2025-03-15` |
| `MERIDIAN_AI_MODE`    | `ai.mode`          | `recorded`   |

Do not commit `.env` to version control.

## Usage

```bash
python -m meridian_workbench
```

Example output with the sample data:

```
C-1002: OVERDUE_NOT_CLOSED (3 days)
C-1004: OVERDUE_NOT_CLOSED (2 days)
C-1005: OVERDUE_NOT_CLOSED (4 days)
C-1006: OVERDUE_NOT_CLOSED (2 days)
4 of 7 cases need attention
```

Run against a different batch date without editing the settings file:

```bash
MERIDIAN_BATCH_DATE=2025-03-15 python -m meridian_workbench
```

### Report format

Each entry in `outputs/attention_report.json` looks like this:

```json
{
  "case_id": "C-1002",
  "order_id": "O-5002",
  "order_status": "SHIPPED",
  "promised_date": "2025-03-07",
  "batch_date": "2025-03-10",
  "needs_attention": true,
  "reason": "OVERDUE_NOT_CLOSED",
  "days_overdue": 3,
  "evidence": "Status SHIPPED, promised 2025-03-07, 3 days overdue as of 2025-03-10",
  "source_note_id": "N-01",
  "needs_interpretation": true
}
```

## AI note interpretation

`ai_client.get_suggestion(note_id, settings)` returns a suggestion for a note: issue family, summary, evidence span, and whether human review is required. In `recorded` mode it reads from `fixtures/recorded_responses.json` instead of calling a model. That makes runs repeatable and works offline. The model may also abstain when a note has too little information (see `N-02`).

Live model calls are not implemented yet. Any mode other than `recorded` raises `NotImplementedError`. The pipeline does not call `ai_client` yet either. It only marks which cases need interpretation.

## Development

```bash
ruff check .     # Lint
ruff format .    # Format
pytest           # Run tests in tests/
```

