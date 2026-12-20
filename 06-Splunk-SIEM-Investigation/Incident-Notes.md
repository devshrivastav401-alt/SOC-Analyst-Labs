# Lab 06 — Incident Notes

**Status:** Prepared; practical not yet started.

> This file is a working log. Add observations only after performing the corresponding step in Splunk. Do not invent search results or event counts.

## 1. Environment Details
- Splunk version:
- Host / operating system:
- Splunk local URL:
- Data inputs configured:
- Indexes available:
- Date and time of practical:

## 2. Exercise Log

### Exercise 01 — Verify Splunk Search & Reporting
- Objective:
- Steps performed:
- Observation:
- Screenshot filename:

### Exercise 02 — Explore the Internal Index
- SPL query:
  ```spl
  index=_internal | head 10
  ```
- Purpose: Review a small sample of Splunk internal events.
- Actual result:
- Time range:
- Screenshot filename:

### Exercise 03 — Identify Available Indexes
- SPL query:
  ```spl
  | eventcount summarize=false index=*
  ```
- Actual result:
- Indexes identified:
- Notes / limitations:
- Screenshot filename:

### Exercise 04 — Review Windows Security Events
- Data source and index:
- SPL query:
- Event IDs observed:
- Time range:
- Actual result:
- Screenshot filename:

### Exercise 05 — Authentication Investigation
- SPL query:
- Account / host / source fields observed:
- Failed logon evidence (4625):
- Successful logon evidence (4624):
- Correlation notes:
- Alternative explanations / limitations:
- Screenshot filename:

### Exercise 06 — Alert Configuration
- Detection objective:
- Search used:
- Trigger condition:
- Alert created?:
- Actual test result:
- Screenshot filename:

## 3. Analyst Observations
Add timestamped observations and distinguish direct evidence from interpretation.

## 4. Questions / Issues
Record ingestion, parsing, field-extraction, time-zone, or search issues encountered.

## 5. Key Learning
Complete after the practical.
