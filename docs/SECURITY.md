# Security Policy

## Supported project state

This repository is currently a documentation foundation. The supported application versions and release policy will be defined when the reviewed source code is published.

## Reporting a vulnerability

Do not publish credentials, private endpoint evidence, exploitable details, or sensitive organizational information in a public issue. Contact the repository owner privately through an appropriate GitHub contact channel and provide a concise description, impact, and safe reproduction details.

## Safe use

- Use only on systems and evidence you are authorized to investigate.
- Run analysis with the minimum privileges required.
- Keep evidence and case databases in access-controlled storage.
- Keep credentials and API keys out of source code and configuration committed to Git.
- Review third-party tools and binaries before deployment.
- Treat parsed event data and IOC feeds as untrusted input.
- Validate findings before taking containment or remediation actions.

## Data handling

Never upload production logs, original EVTX evidence, private reports, or customer data to this public repository. Use synthetic or sanitized samples only.
