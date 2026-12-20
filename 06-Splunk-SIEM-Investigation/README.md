# Lab 06 — Splunk SIEM Investigation

## Status
**Prepared — practical work not yet started.**

This folder is the workspace for a hands-on Splunk Enterprise investigation. No search results, alerts, detections, or incident conclusions are claimed until they are produced and verified during the practical.

## Objective
Build foundational SOC Analyst L1 skills using Splunk Enterprise and Search Processing Language (SPL).

## Environment
- SIEM: Splunk Enterprise (local installation)
- Access method: local web interface
- Splunk user: Administrator (local lab account)
- Data source: To be confirmed during setup
- Host / operating system: To be recorded during the practical

> Do not add passwords, tokens, private keys, or sensitive personal information to this repository.

## Planned Exercises
1. Open Splunk Search & Reporting and verify the local instance.
2. Explore the internal Splunk index with a basic SPL search.
3. Identify available indexes and confirm which Windows event data is present.
4. Ingest or select suitable Windows Security event data, if not already available.
5. Search and review failed logons (Event ID 4625).
6. Correlate failed and successful logons (Event IDs 4625 and 4624) where the data supports it.
7. Build a basic detection search and, if supported by the lab data, configure an alert.
8. Record findings, limitations, and screenshots.

## Evidence
Add genuine screenshots to `Screenshots/` as the exercises are completed. Suggested names:

- `01-splunk-search-and-reporting.png`
- `02-internal-index-search.png`
- `03-available-indexes.png`
- `04-windows-event-search.png`
- `05-authentication-investigation.png`
- `06-alert-configuration.png`

Only add screenshots that show actual work completed. Remove or obscure credentials and sensitive data before uploading.

## SPL Search Log
Record each query actually executed, its purpose, and the observed result in [Incident-Notes.md](./Incident-Notes.md).

## Documentation
- [Incident Notes](./Incident-Notes.md)
- [Incident Report](./Incident-Report.md)
- [Screenshots](./Screenshots/)

## Completion Criteria
- [ ] Splunk instance and Search & Reporting verified
- [ ] Available indexes identified
- [ ] Suitable Windows event data confirmed or ingested
- [ ] SPL searches executed and documented
- [ ] Authentication activity investigated using available evidence
- [ ] Findings and limitations recorded
- [ ] Screenshots captured and reviewed
- [ ] Incident report completed

## Learning Disclaimer
This is a controlled learning exercise. Any simulated events or test data must be clearly labelled as simulated. Conclusions must be limited to the evidence available in the lab.
