# STRIDE Threat Model

## 1. Purpose
This document identifies potential security threats in the authorized OWASP Juice Shop lab and defines risk levels and mitigation strategies.

## 2. Threat Modeling Method
STRIDE is a threat identification framework used to analyze six categories of security risks.

- **S – Spoofing:** Impersonating another user or identity.
- **T – Tampering:** Unauthorized modification of data or inputs.
- **R – Repudiation:** Actions cannot be reliably traced due to insufficient logs.
- **I – Information Disclosure:** Sensitive information is exposed to unauthorized users.
- **D – Denial of Service:** Application availability or resources may be affected.
- **E – Elevation of Privilege:** A user gains permissions beyond their authorized role.

## 3. Risk Scoring

Impact and Likelihood are scored from 1 to 3.

Risk Score = Impact × Likelihood

- 1–2: Low
- 3–4: Medium
- 6–9: High

Scores are preliminary threat-model estimates, not confirmed vulnerability findings.

## 4. Identified Threats

The threat register is stored in `threat-model/stride-register.csv`.

Potential risks include authentication weaknesses, input tampering, insufficient logging, information disclosure, availability issues, and privilege escalation.

## 5. Mitigation Priorities

1. Review authentication and identity controls.
2. Review input validation and secure coding practices.
3. Verify access restrictions and data protection.
4. Review role-based authorization controls.
5. Improve logging and auditability.
6. Review availability safeguards without performing denial-of-service testing.

## 6. Safe Validation

Validation will remain within the authorized local OWASP Juice Shop environment.

Only non-destructive security reviews and controlled checks are permitted. No public or third-party systems will be tested.

## 7. Conclusion

This threat model documents potential security risks and recommended mitigations for the isolated lab. Threats remain identified risks until supported by safe validation evidence.
