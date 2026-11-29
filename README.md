# Windows Endpoint Triage & Threat Intelligence Analyzer

![Dashboard banner](assets/dashboard-banner.svg)

**A Python-based DFIR workbench for authorized Windows endpoint investigations.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit)](https://streamlit.io/)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)](https://sqlite.org/)
[![Focus](https://img.shields.io/badge/Focus-DFIR%20%7C%20Threat%20Hunting-0A66C2)](#)

## Overview

This project supports authorized Windows endpoint triage by parsing event-log evidence, correlating related activity, checking configured indicators of compromise (IOCs), consolidating risk findings, and presenting case results in a Streamlit dashboard.

## Dashboard capabilities

- **Overview** — case metadata, key metrics, and risk-severity distribution.
- **Login Activity** — successful and failed authentication activity.
- **Activity Timeline** — correlated process, network, and DNS activity.
- **Risk Findings** — prioritized detections for analyst review.
- **Account Security** — account lifecycle and privileged-group context.
- **IOC Intelligence** — local IP/domain indicator matching.
- **Application Inventory** — installed application inventory.

## Analysis workflow

1. Collect authorized Windows Security and Sysmon EVTX files plus an application inventory export.
2. Preserve evidence integrity with SHA-256 hashes as part of the collection workflow.
3. Parse Security and Sysmon events and load Hayabusa timeline JSON.
4. Analyze logons, account lifecycle, processes, network connections, and DNS queries.
5. Match observed indicators against the local IOC configuration.
6. Correlate activity and consolidate risk findings.
7. Store investigation results in SQLite and review them in the dashboard.

## Repository structure

```text
.
├── app.py                  # Streamlit dashboard
├── assets/                 # Dashboard banner artwork
├── config/                 # Local settings and synthetic IOC examples
├── database/               # SQLite database manager
├── docs/                   # Architecture, workflow, security and setup docs
├── modules/                # Analysis and correlation modules
├── parsers/                # Windows event-log parsers
├── tests/                  # Test scripts
└── requirements.txt        # Python dependencies
```

**Complete source package:** [Download Windows-Triage-Analyzer-source-reviewed.zip](Windows-Triage-Analyzer-source-reviewed.zip). The archive contains the reviewed Python application, modules, parsers, tests, configuration examples, requirements, and dashboard banner asset.

## Quick start (Windows)

Prerequisite: Python 3.11 or later.

```powershell
git clone https://github.com/Idreesalikhan/windows-endpoint-triage-threat-intelligence-analyzer.git
cd windows-endpoint-triage-threat-intelligence-analyzer
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

The dashboard expects a local SQLite case database at `database/triage.db`. A fresh clone does not contain case records or forensic evidence. Extract the source archive into the repository directory, install dependencies, and configure evidence paths in `config/settings.json` for your own authorized lab.

### Hayabusa integration

The repository does not bundle Hayabusa executable binaries or its full rule distribution. Download the appropriate release from the [official Hayabusa releases](https://github.com/Yamato-Security/hayabusa/releases), verify it, and configure it locally if required.

## Testing

Some tests are evidence-driven and expect EVTX/CSV files and generated Hayabusa output. They require a prepared lab dataset and are not expected to pass on a clean clone without evidence.

## Security, privacy and limitations

- Use only on systems and evidence you are authorized to investigate.
- Never commit original EVTX files, endpoint exports, case databases, reports, credentials, API keys, or private company data.
- Included IOC examples are synthetic testing indicators, not a live threat feed.
- A zero IOC-match count does **not** prove an endpoint is clean.
- Findings are analyst leads, not an automated verdict; validate detections against context and original evidence.
- Review [Evidence Handling](docs/EVIDENCE_HANDLING.md), [Security](docs/SECURITY.md), and [Limitations](docs/LIMITATIONS.md).

## Documentation

- [Architecture](docs/ARCHITECTURE.md) · [DFIR workflow](docs/DFIR_WORKFLOW.md) · [Evidence handling](docs/EVIDENCE_HANDLING.md)
- [Installation](docs/INSTALLATION.md) · [Limitations](docs/LIMITATIONS.md) · [Contributing](docs/CONTRIBUTING.md) · [Security policy](docs/SECURITY.md)

## Author

**Idrees Ali** · [GitHub @Idreesalikhan](https://github.com/Idreesalikhan)
