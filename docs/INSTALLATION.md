# Installation

## Current status

The repository currently contains the documentation foundation. The complete application source and a verified dependency lock/requirements file have not yet been published. Therefore, these instructions are a preparation checklist, not a claim that a clean installation has been tested from this repository.

## Planned environment

- Windows 10/11 analysis workstation
- Python version matching the source release
- Git
- Hayabusa release compatible with the integration
- Python packages specified by the eventual dependency manifest

## Planned setup

After the application source and dependency manifest are published:

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the pinned dependencies from the repository's dependency file.
4. Review the example configuration and set local evidence/output paths.
5. Install or configure the supported Hayabusa binary if required.
6. Place authorized evidence in a local evidence directory (never inside a public repository).
7. Run the documented tests.
8. Start the Streamlit application using the command documented by the source release.

## Windows PowerShell environment example

```powershell
git clone https://github.com/Idreesalikhan/windows-endpoint-triage-threat-intelligence-analyzer.git
cd windows-endpoint-triage-threat-intelligence-analyzer

py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

The exact Python version, package installation command, configuration schema, and application launch command will be finalized after the actual source tree is added and tested.
