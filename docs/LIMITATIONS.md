# Limitations and Analyst Guidance

## Telemetry coverage

Analysis is limited to the events that were collected and retained. Missing Sysmon configuration, disabled audit policies, log rollover, collection gaps, or unsupported event formats can prevent relevant activity from appearing.

## Detection quality

Hayabusa rules and local analysis logic can produce false positives or miss activity. A detection is an investigative lead and must be validated against its underlying event, endpoint context, and other available evidence.

## IOC matching

IOC matching depends on the quality, freshness, and scope of the configured indicator dataset. A result of zero matches means only that no configured indicator matched the observables processed in that run. It does **not** mean the endpoint is clean or uncompromised.

## Process and network context

Process-to-network or process-to-DNS relationships depend on the event fields and telemetry available. Do not infer a relationship when the source evidence does not support it.

## Time interpretation

Time-zone differences, clock drift, and inconsistent timestamp formats can affect event ordering. Preserve original timestamps and document normalization.

## Risk scoring

Risk severity is a prioritization aid. It is not a probability of compromise, a confirmed incident verdict, or a substitute for analyst review.

## Scope

The project is focused on Windows endpoint triage. It is not a replacement for enterprise EDR, full disk forensic acquisition, memory forensics, network packet analysis, or a complete incident-response program.

## Validation

Before relying on results in an operational investigation, validate parsers, detection logic, database behavior, and dashboard output using controlled test data and known expected results.
