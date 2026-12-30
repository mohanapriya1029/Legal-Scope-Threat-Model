V# Authorized Security Lab – Legal Scope & STRIDE Threat Modeling

## Project Overview
This project establishes a controlled cybersecurity lab using Kali Linux, Docker, and OWASP Juice Shop to practice security assessment planning, asset inventory, threat modeling, and evidence documentation.

## Objectives
- Establish a local authorized security testing environment.
- Identify lab assets and their security boundaries.
- Document authorization scope and Rules of Engagement.
- Perform STRIDE-based threat identification.
- Assess preliminary risk levels and recommend mitigations.
- Maintain structured assessment evidence.

## Lab Environment
| Component | Description |
|---|---|
| Security Testing OS | Kali Linux |
| Container Runtime | Docker |
| Practice Application | OWASP Juice Shop |
| Application URL | http://127.0.0.1:3000 |
| Lab Scope | Localhost-only |

## Project Structure
- `inventory/` – Asset inventory
- `docs/` – Authorization, rules, threat model, final report
- `threat-model/` – STRIDE threat register
- `diagrams/` – Data flow diagram
- `evidence/` – Verification outputs and evidence index

## Threat Modeling
STRIDE categories:
- Spoofing
- Tampering
- Repudiation
- Information Disclosure
- Denial of Service
- Elevation of Privilege

Risk scoring uses preliminary Impact × Likelihood estimates. Threats are not confirmed vulnerabilities unless safely validated.

## Safety and Authorization
All testing is restricted to the local lab environment.

Public websites, third-party networks, college/company infrastructure, destructive testing, and denial-of-service testing are excluded.

## Project Status
- Local lab setup: Verified
- Asset inventory: Documented
- Authorization scope: Documented
- Rules of Engagement: Documented
- STRIDE threat register: Created
- Data flow diagram: Documented
- Evidence collection: Initial verification outputs collected
- Final assessment report: Created

## Disclaimer
This project is an educational self-managed security lab. It does not provide authorization to test external systems.
