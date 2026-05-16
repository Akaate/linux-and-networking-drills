# Week 2 Networking Runbook — Akaate

## What This Folder Is
This is my Week 2 submission for the DevOps bootcamp networking task.
It contains a service script, networking evidence, and a troubleshooting
runbook written from operational inspection of the host.

## Submission Structure

| Path | What It Contains |
|------|-----------------|
| notes/README.md | This file — overview and navigation |
| notes/script-explanation.txt | Explanation of what the script does |
| notes/troubleshooting-runbook.md | Step by step network troubleshooting guide |
| notes/recovery-log.md | Log of any issues found and resolved |
| scripts/start-simple-service.sh | Script to start a simple network service |
| evidence/port-selection.txt | Port choice and reasoning |
| evidence/local-healthy-checks.txt | Checks when service is running correctly |
| evidence/local-failure-checks.txt | Checks when service is stopped/failing |
| evidence/public-endpoint-checks.txt | Checks from outside the host |

## Author
Name: Akaate
Bootcamp: Week 2 — Networking Runbook
Submission Date: []
Server:




# Week 2 Networking Submission
**Author:** Akaate  
**Server:** akaate@100.53.214.52  
**Date:** May 2026

---

## What this submission contains

This folder contains evidence and notes from Week 2 networking tasks.
It covers local service testing, port behaviour, and public endpoint 
investigation.

---

## Assigned Port
Port: 8000
(chosen from the allowed range 8000-8020)

---

## Folder Structure

week02-submissions/akaate-networking-runbook/
│
├── scripts/
│   └── start-simple-service.sh   ← the script that runs the service
│
├── evidence/
│   ├── local-healthy-checks.txt  ← proof service worked correctly
│   ├── local-failure-checks.txt  ← proof of failure scenarios
│   ├── port-selection.txt        ← proof of port chosen
│   └── public-endpoint-checks.txt ← public URL investigation
│
└── notes/
    ├── README.md                 ← this file
    ├── script-explanation.txt    ← line by line script breakdown
    ├── troubleshooting-runbook.md ← step by step guide
    └── recovery-log.md           ← incident log

---

## How to verify this submission

1. Read this README first
2. Open notes/troubleshooting-runbook.md for full walkthrough
3. Check evidence/ folder for raw terminal output proof
4. Read notes/recovery-log.md for what broke and how it was fixed 
