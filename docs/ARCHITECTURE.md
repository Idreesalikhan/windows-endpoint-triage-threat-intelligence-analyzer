# Architecture

## Purpose

The analyzer is designed as a modular Windows endpoint triage workflow. Evidence is collected first, parsed into structured records, correlated by analysis modules, stored per investigation case, and reviewed in a dashboard.

## Logical components

| Component | Responsibility |
|---|---|
| Evidence collection | Gather authorized event-log and inventory exports from the endpoint |
| Integrity checks | Calculate SHA-256 hashes and record evidence metadata |
| Parsers | Convert supported EVTX and inventory sources into structured records |
| Detection integration | Load Hayabusa timeline output and summarize detections |
| Analysis modules | Analyze accounts, logons, processes, network connections, DNS, and IOCs |
| Correlation | Relate events and findings into investigation context |
| Risk analysis | Consolidate relevant detections for analyst prioritization |
| Database | Persist cases, evidence-derived records, and findings in SQLite |
| Dashboard | Present case summaries, activity, and findings through Streamlit |

## Data flow

```text
Windows endpoint evidence
        |
        v
Evidence inventory + SHA-256
        |
        v
EVTX / CSV parsers + Hayabusa output
        |
        v
Analysis and correlation modules
        |
        v
IOC checks + risk consolidation
        |
        v
SQLite case database
        |
        v
Streamlit investigation dashboard
```

## Design principles

- Keep evidence acquisition separate from analysis.
- Preserve original evidence; analyze working copies.
- Retain source event identifiers where available to support traceability.
- Keep findings explainable by recording the underlying event or detection references.
- Treat automated severity as triage guidance, not a final incident determination.
- Keep case data and sensitive evidence out of source control.

## Implementation note

This document describes the intended logical architecture based on the project's development workflow. Exact module names, interfaces, and data schemas will be aligned with the reviewed source code when it is published.
