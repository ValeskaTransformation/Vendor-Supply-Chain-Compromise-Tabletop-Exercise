# Incident Response Decisions

## Exercise: Vendor Supply Chain Compromise & Ransomware

**Role:** SOC Analyst  
**Organization:** Northstar Financial Services (fictional)

### Question 1 – Initial Detection
**Decision:** Isolate affected computers and document suspicious activity.

**Reasoning:** Containment helps prevent further spread while preserving information needed for investigation.

### Question 2 – Incident Escalation
**Decision:** Expand containment and investigate potentially affected systems and privileged accounts.

**Reasoning:** The incident may extend beyond the initially identified computer. Determining the scope is essential.

### Question 3 – Potential Data Exfiltration
**Decision:** Preserve logs, investigate transferred data, and escalate potential exposure.

**Reasoning:** Investigators must establish what information may have been accessed or transferred before drawing conclusions.

### Question 4 – Vendor Compromise
**Decision:** Restrict compromised vendor software, identify affected systems, and preserve evidence.

**Reasoning:** A compromised vendor update can introduce risk across multiple systems. The organization must determine its exposure.

### Question 5 – Attacker Persistence
**Decision:** Investigate unauthorized administrative accounts, isolate affected systems, and preserve evidence.

**Reasoning:** Unauthorized accounts may allow an attacker to maintain access even after initial containment.

### Question 6 – Recovery
**Decision:** Verify clean backups, remove the threat, and restore systems in a controlled environment.

**Reasoning:** Restoring systems before confirming they are safe could reintroduce the threat.

### Question 7 – Post-Recovery Validation
**Decision:** Investigate new alerts, maintain isolation of suspicious systems, and verify account security.

**Reasoning:** Recovery must include validation and monitoring to identify signs of continuing compromise.

### Question 8 – Incident Reporting
**Decision:** Prepare an accurate briefing and distinguish confirmed facts from potential exposure.

**Reasoning:** Leadership and other authorized stakeholders need reliable information to make informed decisions.

### Question 9 – Lessons Learned
**Decision:** Strengthen vendor risk assessments, software integrity verification, and continuous monitoring.

**Reasoning:** Improving third-party security controls can reduce the likelihood and impact of future supply chain incidents.

### Question 10 – Final Incident Report
**Decision:** Document the incident timeline, root cause, affected systems, evidence, response, recovery, business impact, and corrective actions.

**Reasoning:** Complete reporting supports accountability, future investigations, and continuous security improvement.

## Final Result
**Score:** 10/10 (100%)

All 10 decisions were evaluated as correct within this simulated exercise.

**Disclaimer:** This document describes a fictional, self-directed tabletop simulation inspired by CISA exercise concepts. It is not an official CISA exercise or assessment.

