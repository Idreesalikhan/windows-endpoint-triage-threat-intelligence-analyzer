# Evidence Handling

## Core requirements

1. Obtain authorization before collecting or examining endpoint data.
2. Record who collected the evidence, when it was collected, from which host, and by what method.
3. Preserve original evidence in a controlled location.
4. Perform analysis on verified working copies.
5. Calculate SHA-256 hashes at acquisition and after transfer.
6. Restrict access to evidence and case databases.
7. Document every transfer, transformation, and analysis step.

## Evidence register

Maintain a register with at least these fields:

| Field | Description |
|---|---|
| Case ID | Unique investigation identifier |
| Evidence ID | Unique identifier for the evidence item |
| Hostname | Source endpoint |
| Filename | Original evidence filename |
| Source | Original path or collection method |
| Collected by | Collector identity or role |
| Acquired at | Date/time and time zone |
| File size | Size in bytes |
| SHA-256 | Hash calculated at acquisition |
| Verified SHA-256 | Hash after transfer or before analysis |
| Storage location | Controlled evidence location |
| Notes | Collection issues or relevant context |

## Timestamp handling

Windows event data may contain UTC timestamps while the analyst workstation displays local time. Preserve the source timestamp and its time-zone context. Avoid silently converting timestamps or comparing values from different time zones without normalization.

## Chain of custody

For each handoff, record the releasing and receiving person or role, date/time, purpose, evidence identifier, and integrity verification result. Store the register separately from the evidence being examined.

## Source control restrictions

Do not commit:

- Original EVTX files or endpoint exports.
- User, host, domain, or network identifiers that have not been sanitized.
- Case databases or investigation reports containing sensitive information.
- Credentials, access tokens, private keys, or production configuration.
- Screenshots that expose personal, organizational, or security-sensitive details.

Use synthetic evidence or carefully sanitized examples for repository demonstrations.
