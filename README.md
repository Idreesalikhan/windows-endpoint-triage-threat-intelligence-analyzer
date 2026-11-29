# Windows Endpoint Triage & Threat Intelligence Analyzer

A Windows digital-forensics and incident-response (DFIR) project for collecting endpoint evidence, parsing Windows event logs, correlating security activity, matching indicators of compromise (IOCs), and presenting investigation results through a Streamlit dashboard.

> **Project status:** Documentation and repository foundation are in place. The complete application source is not yet published in this repository. It will be added after the local project is reviewed and sanitized. Features described below reflect the current project workflow; availability may depend on the uploaded source version and evidence collected.

## Objectives

- Support repeatable Windows endpoint triage and investigation.
- Preserve evidence integrity through SHA-256 hashing.
- Parse Windows Security and Sysmon EVTX evidence.
- Integrate Hayabusa timeline detections.
- Correlate account lifecycle, authentication, process, network, and DNS activity.
- Compare observed indicators with a local IOC dataset.
- Consolidate findings into risk-oriented investigation results.
- Store case data in SQLite and present it through a Streamlit dashboard.

## Investigation workflow

1. **Evidence acquisition** — collect authorized Windows event logs and application inventory data.
2. **Integrity verification** — calculate and record SHA-256 hashes before analysis.
3. **Parsing and detection** — parse supported EVTX sources and process Hayabusa JSON output.
4. **Correlation** — examine account changes, logons, processes, network connections, DNS queries, and related activity.
5. **Threat-intelligence checks** — compare supported observables against configured local IOCs.
6. **Risk triage** — consolidate detections and correlated findings for analyst review.
7. **Case review** — store results in SQLite and explore them in the Streamlit dashboard.

See [DFIR Workflow](docs/DFIR_WORKFLOW.md), [Architecture](docs/ARCHITECTURE.md), and [Evidence Handling](docs/EVIDENCE_HANDLING.md).

## Current project capabilities

The development workflow has included:

- Windows Security EVTX parsing.
- Sysmon EVTX parsing.
- Hayabusa JSON result loading and severity/event summaries.
- Account lifecycle correlation, including account creation, privileged-group changes, and deletion events.
- Login activity analysis.
- Process, network, and DNS event analysis.
- Local IOC matching.
- Activity correlation and consolidated risk findings.
- SQLite case storage.
- Streamlit dashboard views for investigation summaries and findings.

**Important:** A capability being listed here does not guarantee that every module is present in this repository yet. The source code and tests will be published after the sanitized project archive is supplied and reviewed.

## Technology

- Python
- Streamlit
- SQLite
- Windows Event Logs (EVTX)
- Sysmon
- [Hayabusa](https://github.com/Yamato-Security/hayabusa)
- python-evtx
- pandas

Exact dependency versions and tested setup instructions will be documented with the source release.

## Repository layout

```text
.
├── README.md
├── .gitignore
└── docs/
    ├── ARCHITECTURE.md
    ├── CONTRIBUTING.md
    ├── DFIR_WORKFLOW.md
    ├── EVIDENCE_HANDLING.md
    ├── INSTALLATION.md
    ├── LIMITATIONS.md
    └── SECURITY.md
```

The application folders (for example `modules/`, `parsers/`, `database/`, `tests/`, and `app.py`) will be added from the reviewed source project.

## Safety and privacy

- Use this project only on systems and evidence you are authorized to examine.
- Do not commit original EVTX files, PCAPs, endpoint exports, case databases, or investigation reports containing sensitive information.
- Never commit credentials, API keys, access tokens, or private configuration.
- Use synthetic or properly sanitized samples for demonstrations.
- Review [Security](docs/SECURITY.md) and [Evidence Handling](docs/EVIDENCE_HANDLING.md) before publishing data.

## Known limitations

This is an analyst-assistance and triage tool, not an automated verdict engine. Detection coverage depends on available telemetry, collection configuration, parser support, and IOC quality. A lack of IOC matches does **not** establish that an endpoint is clean. Review [Limitations](docs/LIMITATIONS.md).

## Development status

The project is being prepared for a reproducible public release. The next repository update will add the reviewed application source, dependency manifest, and tests. Until then, this repository is a documentation foundation rather than a runnable application.

## Author

**Idrees Ali**  
GitHub: [@Idreesalikhan](https://github.com/Idreesalikhan)
