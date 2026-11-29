<div align="center">

# Windows Endpoint Triage & Threat Intelligence Analyzer

**A Python-based DFIR workbench for Windows endpoint investigations.**

![Project banner](assets/dashboard-banner.jpg)

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit)](https://streamlit.io/)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite)](https://sqlite.org/)
[![Focus](https://img.shields.io/badge/Focus-DFIR%20%7C%20Threat%20Hunting-0A66C2)](#)

</div>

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
├── app.py
├── assets/                 # Dashboard banner artwork
├── config/                 # Application settings and demo IOC data
├── database/               # SQLite schema and persistence layer
├── docs/                   # Architecture, workflow, security and setup docs
├── modules/                # Correlation, detection and risk analysis
├── parsers/                # EVTX and login parsers
├── tests/                  # Unit and evidence-driven test scripts
└── requirements.txt
```

## Quick start (Windows)

Prerequisite: Python 3.11 or later.

```powershell
git clone https://github.com/Idreesalikhan/windows-endpoint-triage-threat-intelligence-analyzer.git
cd windows-endpoint-triage-threat-intelligence-analyzer
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m streamlit run app.py
```

The dashboard expects a local SQLite case database at `database/triage.db`. Initialize/populate it using the project's investigation pipeline and authorized evidence; a fresh clone does not contain case records or forensic evidence. Configure evidence paths in `config/settings.json` for your own lab.

### Hayabusa integration

The repository does not bundle Hayabusa executable binaries. Download the appropriate release for your platform from the [official Hayabusa releases](https://github.com/Yamato-Security/hayabusa/releases), verify it, and configure its path locally if you use the integration. Hayabusa is an optional external tool, not a pip dependency.

## Dependencies

See [`requirements.txt`](requirements.txt).

## Testing

Run the test suite with:

```powershell
python -m pytest tests -q
```

Some scripts in `tests/` are evidence-driven and expect EVTX files under the configured evidence directory and/or a generated Hayabusa timeline under `output/`. They require a prepared lab dataset and are not expected to pass on a clean clone without evidence.

## Security, privacy and limitations

- Use only on systems and evidence you are authorized to investigate.
- Never commit original EVTX files, endpoint exports, case databases, reports, credentials, API keys, or private company data.
- Included IOC entries are synthetic testing indicators, not a live threat feed.
- A zero IOC-match count does **not** prove an endpoint is clean.
- Findings are analyst leads, not an automated verdict; validate detections against context and original evidence.
- Review [`docs/EVIDENCE_HANDLING.md`](docs/EVIDENCE_HANDLING.md), [`docs/SECURITY.md`](docs/SECURITY.md), and [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md).

## Documentation

- [Architecture](docs/ARCHITECTURE.md) · [DFIR workflow](docs/DFIR_WORKFLOW.md) · [Evidence handling](docs/EVIDENCE_HANDLING.md)
- [Installation](docs/INSTALLATION.md) · [Limitations](docs/LIMITATIONS.md) · [Contributing](docs/CONTRIBUTING.md) · [Security policy](docs/SECURITY.md)

## Author

**Idrees Ali** · [GitHub @Idreesalikhan](https://github.com/Idreesalikhan)
