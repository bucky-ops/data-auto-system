# Data Auto System

**What:** A Python application for CSV analysis, dashboards and scheduled reporting. **Why:** Reduce repeated manual steps when teams turn operational data into usable summaries.

## Screenshot

![Data Auto System dashboard placeholder](docs/screenshots/dashboard-overview.png)

Replace this placeholder with a screenshot captured from the current local application.

## Problem and intended users

Operations, sales and research teams often repeat the same data preparation, charting and report-export steps. This project provides a local workflow for uploading CSV data, viewing analysis and generating reports.

## Features documented in this repository

- CSV upload and data preview through a dashboard.
- Flask and Streamlit dashboard entry points.
- Analysis scripts and command-line modes.
- Configurable scheduled analysis.
- Chart and report outputs, including PDF, CSV and Excel exports.
- Optional email notifications through SMTP configuration.

These are repository features, not measured time or productivity gains. Validate each option in the current environment before using it for a live workflow.

## Stack

- Python
- Flask
- Streamlit
- pandas and the packages listed in `requirements.txt`
- YAML configuration
- Local file-based inputs and report outputs

## 60-second quickstart

```bash
git clone https://github.com/collins-muchiri/data-auto-system.git
cd data-auto-system
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install dependencies and start the dashboard:

```bash
pip install -r requirements.txt
python run_system.py --mode dashboard
```

Open `http://localhost:8501` when the Streamlit dashboard is started. The repository also documents `python run_system.py --mode analyze` for command-line analysis and `python run_system.py --mode scheduler` for scheduled runs.

## Architecture

```text
CSV file supplied by the user
        |
        v
Python analysis and automation scripts
        |
        +----> Flask dashboard
        |
        +----> Streamlit dashboard
        |
        v
Charts and report exports
        |
        +----> Optional scheduler
        |
        +----> Optional SMTP email notification
```

## Results

**Current outputs:** data preview, descriptive analysis, visualisations and downloadable report files, depending on the selected workflow and installed dependencies.

No runtime benchmark, user count or time-saving percentage is claimed. The results depend on the supplied CSV structure, configuration and the execution path used.

## Data sources

- Primary input: CSV files supplied by the person running the application.
- Optional sample or test data: use only files present in the repository and identify them as sample data.
- The project does not claim a built-in UN, NGO or beneficiary dataset.

## Limitations

- Output quality depends on the completeness, format and definitions in the uploaded data.
- This is a general data-automation project, not a validated M&E system. It does not automatically define programme indicators, results frameworks or beneficiary disaggregation rules.
- Scheduling and email features require correct local configuration and credentials.
- Review access controls, secrets handling, backups and error handling before using sensitive or operational records.

## Roadmap

1. Add a small, documented sample CSV and expected-output fixture.
2. Add input-schema validation and explicit missing-value checks.
3. Add reusable indicator and disaggregation configuration for M&E use cases.
4. Add run logs and report provenance so users can trace each output to its input file and configuration.
5. Add automated tests for the dashboard, scheduler and export paths.
6. Document secure deployment and SMTP setup separately from local development.

## Licence

MIT. See [LICENSE](LICENSE).