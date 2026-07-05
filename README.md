# Alaska DHSS Birth Defect Registry — NIST 800-53 Media Protection Audit

## Overview
This repository contains a simulated compliance audit completed as a hands-on lab exercise from the Simply Cyber GRC Analyst Masterclass. It demonstrates the core deliverables of a real-world GRC audit: control testing, risk assessment, prioritized remediation planning, and executive-level reporting.

## Scenario
The audit evaluates the Alaska Birth Defect Registry's Media Protection practices against the NIST SP 800-53 Revision 5 Moderate security control baseline, based on the system's actual System Security Plan (SSP): *"Alaska Birth Defect Registry Security Plan"* (Attachment 24/25, State of Alaska Department of Health and Social Services, Version 2014-01).

## Scope
Media Protection (MP) control family — 8 base controls and applicable enhancements.

## Objective
Determine the implementation status of each control, assess residual risk for any gaps, and recommend prioritized remediation.

## Methodology
Each control was evaluated through document review of the source SSP against NIST SP 800-53 Rev 5 control requirements, and assigned a disposition: In Place, Partially In Place, Not In Place, or N/A. For any control not fully in place, risk was assessed using the NIST SP 800-30 Rev 1 methodology — threat identification, vulnerability description, likelihood and impact scoring (0–10 scale), and an overall risk rating (Likelihood × Impact).

## Key Findings
Of the 8 controls assessed, none were fully in place. All findings fell within the Moderate risk band (25–64) — no control rated Low or High. The highest-scored finding, MP-7 (Media Use), reflects a complete absence of removable media controls, creating risk of malware introduction that could disrupt registry operations rather than solely exposing data. The majority of remaining findings trace back to a single root cause: the absence of an organization-specific, operationalized media protection policy — addressing this would improve five of the eight controls at once.

## Skills Demonstrated
Control testing against a named framework baseline, evidence-based finding articulation, disposition determination, quantitative risk assessment (NIST SP 800-30), prioritized remediation planning, and executive-level audit reporting.

## Tools and Frameworks
- NIST SP 800-53 Revision 5 — *Security and Privacy Controls for Information Systems and Organizations*
- NIST SP 800-30 Revision 1 — *Guide for Conducting Risk Assessments*
- Microsoft Excel (control testing workbook, dynamic risk visualization)

## Repository Contents
- `README.md` — this file
- `audit-workbook.xlsx` — full control-by-control testing workbook: findings, dispositions, risk analysis, and remediation recommendations
- `audit-summary-report.docx` — executive-level summary report with prioritized recommendations and risk visualization

## Limitations
This audit was conducted as an academic exercise and does not represent an official or authorized assessment of the State of Alaska Department of Health and Social Services. It is based solely on document review of a single static SSP; no live system access, physical inspection, or actual personnel interviews were conducted.
