# Rules of Engagement (ROE)

## 1. Purpose
Define safe and authorized rules for conducting security assessments in a local cybersecurity lab.

## 2. Authorized Target
- Application: OWASP Juice Shop
- URL: http://127.0.0.1:3000
- Environment: Local Docker Container
- Testing Machine: Kali Linux

## 3. Testing Window
Testing will be performed only during the project owner's approved lab session.

## 4. Permitted Activities
- Application availability checks
- Asset inventory
- Security configuration review
- Threat modeling
- Controlled, non-destructive vulnerability validation
- Documentation and evidence collection

## 5. Prohibited Activities
- Testing public or third-party systems
- Denial-of-service attacks
- Destructive testing
- Unauthorized data access
- Attacking systems outside the defined lab
- Disrupting other running services

## 6. Risk Management
All activities must be reviewed for potential impact before execution.

Testing must remain limited to the local lab.

## 7. Evidence Handling
- Store screenshots and logs in the project evidence directory.
- Avoid collecting personal or confidential data.
- Record date, activity, target, and result for each evidence item.
- Keep evidence limited to project requirements.

## 8. Incident Escalation
If unexpected behavior or system impact occurs:
1. Stop testing immediately.
2. Stop the affected lab container if necessary.
3. Record the incident and relevant logs.
4. Review the environment before restarting.

## 9. Safe Stop Conditions
Testing must stop if:
- The target is outside the approved scope.
- The lab becomes unstable.
- Unexpected sensitive data appears.
- Any activity affects a system outside the lab.
- The project owner requests testing to stop.

## 10. Cleanup
- Stop lab containers when testing is complete.
- Preserve required project evidence.
- Remove temporary files only after confirming they are not needed.

## 11. Authorization
All testing is restricted to the explicitly authorized local lab.

This document defines project rules and does not represent an external organization's signed authorization.

## 12. Conclusion
These rules ensure that the security assessment remains controlled, documented, and within the approved testing boundaries.
