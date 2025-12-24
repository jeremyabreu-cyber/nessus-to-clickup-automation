# nessus-to-clickup-automation
Nessus → ClickUp Vulnerability Automation
Overview

This project demonstrates an automated vulnerability management workflow that integrates Nessus scan results with ClickUp task creation.
The goal was to replicate an enterprise-style vulnerability tracking process similar to ACAS → ticketing systems used in real security operations.

Instead of manually reviewing scans and copy-pasting findings, this lab focuses on automation, accuracy, and workflow discipline.

Architecture

Tools & Components

Nessus (Basic Network & Credentialed Scans)

PowerShell (execution & scan-type control)

Python (CSV parsing and logic)

ClickUp API (task creation and tracking)

High-Level Flow

Nessus scan runs against lab hosts

Scan results are exported as CSV

Analyst runs the appropriate PowerShell script

Findings are parsed and normalized

A ClickUp task is automatically created in the correct list

Findings are tracked for remediation and follow-up

This mirrors how vulnerability data flows in production environments—scan → triage → ticket → remediation.

Scan Types Supported
Basic Network Scan

Unauthenticated

External visibility

Service and exposure discovery

Lower fidelity, broader scope

Credentialed Scan

Authenticated OS-level inspection

Patch and configuration weaknesses

Higher accuracy and severity confidence

Each scan type is routed to a separate ClickUp list to prevent misclassification and reporting errors.

Why This Exists

Running vulnerability scans is easy.
Managing vulnerabilities correctly is the hard part.

This lab emphasizes:

Proper separation of scan types

Reduction of manual analyst effort

Consistent tracking of findings

Clear handoff to remediation

The focus is on operational maturity, not just tooling.

Security Considerations

No credentials, API keys, or tokens are stored in this repository

Configuration values are abstracted or sanitized

Intended for lab and educational use only

Skills Demonstrated

Vulnerability management lifecycle understanding

Nessus scan interpretation

PowerShell automation

Python data parsing

REST API integration

Blue team operational thinking

Future Enhancements

Direct Nessus API ingestion (no manual CSV export)

CVSS-based severity thresholds

Automatic remediation status updates

Elastic/SIEM enrichment of findings

Disclaimer

This project was built for learning and demonstration purposes in a controlled lab environment.
It is not intended for use against systems without explicit authorization.
