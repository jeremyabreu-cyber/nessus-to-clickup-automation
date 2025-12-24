# Nessus → ClickUp Vulnerability Automation

## Overview
This project demonstrates an automated vulnerability management workflow that integrates Nessus scan results with ClickUp task creation. The goal was to replicate an enterprise-style vulnerability tracking process similar to ACAS → ticketing systems used in real security operations.

Instead of manually reviewing scan results and creating tickets by hand, this lab focuses on automation, accuracy, and operational discipline.

---

## Architecture

### Tools & Components
- Nessus (Basic Network & Credentialed Scans)
- PowerShell (execution control and scan-type selection)
- Python (CSV parsing and logic)
- ClickUp API (task creation and tracking)

### Workflow
1. Nessus scan is executed against lab hosts  
2. Scan results are exported as CSV  
3. The appropriate PowerShell script is executed based on scan type  
4. Findings are parsed and normalized  
5. A ClickUp task is automatically created in the correct list  
6. Vulnerabilities are tracked for remediation and follow-up  

This mirrors real-world vulnerability management pipelines used in enterprise environments.

---

## Scan Types Supported

### Basic Network Scan
- Unauthenticated scanning
- External visibility and service discovery
- Broad coverage with lower confidence findings

### Credentialed Scan
- Authenticated OS-level inspection
- Patch and configuration vulnerability detection
- Higher accuracy and severity confidence

Each scan type maps to a separate ClickUp list to prevent misclassification and reporting errors.

---

## Purpose
Running vulnerability scanners is easy.  
Managing vulnerabilities correctly is not.

This lab emphasizes:
- Separation of scan types
- Reduction of manual analyst effort
- Consistent vulnerability tracking
- Clear remediation workflows

The focus is on operational maturity, not just tooling.

---

## Security Notes
- No credentials, API keys, or tokens are included
- Configuration values are sanitized or abstracted
- Scripts are intended for lab and educational use only

---

## Skills Demonstrated
- Vulnerability management lifecycle understanding
- Nessus scan analysis and interpretation
- PowerShell automation
- Python-based data parsing
- REST API integration
- Blue team operational thinking

---

## Future Enhancements
- Direct Nessus API ingestion
- CVSS-based severity thresholds
- Automated remediation status updates
- SIEM enrichment and correlation

---

## Disclaimer
This project was developed for learning and demonstration purposes in a controlled lab environment.  
Do not run vulnerability scans against systems without explicit authorization.
