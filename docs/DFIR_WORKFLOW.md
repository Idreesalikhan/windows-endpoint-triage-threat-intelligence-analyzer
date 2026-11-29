# DFIR Investigation Workflow

## 1. Prepare the case

- Assign a unique case identifier and descriptive case name.
- Record the endpoint hostname, collection time, time zone, collector, and authorization.
- Document the scope and the evidence sources expected for the investigation.

## 2. Acquire evidence

The current project workflow has used these evidence types:

- Windows Security event log (`Security.evtx`)
- Sysmon event log (`Sysmon.evtx`)
- Application inventory export (`Applications.csv`)

Collect only the data required and authorized for the case. Record missing or unavailable sources.

## 3. Verify integrity

Calculate a SHA-256 hash for each acquired evidence file. Record the filename, size, hash, acquisition time, and storage location. Recalculate hashes after transfer and compare them with the original values.

## 4. Parse and detect

- Parse supported Windows Security events.
- Parse supported Sysmon events.
- Load the output produced by the configured Hayabusa version.
- Parse application inventory data where supported.
- Preserve event record IDs, event IDs, timestamps, hostnames, and source references when available.

## 5. Analyze and correlate

Review the evidence in context:

- **Account security:** account creation, deletion, and privileged group membership changes.
- **Authentication:** successful and failed logons, account names, and logon types.
- **Process activity:** process creation and related Sysmon telemetry where collected.
- **Network activity:** observed connections, destinations, ports, and associated process data where available.
- **DNS activity:** queried domains and related telemetry.
- **Threat intelligence:** compare supported observables against the configured local IOC dataset.
- **Timeline:** place relevant events in chronological order.

## 6. Assess risk

Consolidate relevant detections and analysis findings. Review severity, supporting event references, context, possible benign explanations, and evidence gaps. Validate important findings manually before drawing conclusions.

## 7. Document and close

Record:

- Findings and supporting evidence references.
- Analyst interpretation and confidence.
- False-positive or benign explanations considered.
- Evidence gaps and limitations.
- Actions taken, recommendations, and case disposition.

## Demonstration dataset

One development test dataset produced the following snapshot:

| Measurement | Observed result |
|---|---:|
| Hayabusa detections | 1,400 |
| Login events | 593 |
| Successful logins | 592 |
| Failed logins | 1 |
| Process events | 59 |
| Network connections | 325 |
| DNS queries | 63 |
| Activity events | 447 |
| Account findings | 1 |
| Application inventory entries | 6 |
| IOC matches | 0 |
| Risk findings | 5 (2 high, 3 medium) |

These figures describe one development test run only. They are not benchmarks, universal expected results, or proof that an endpoint is safe.
