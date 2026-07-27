# AWS Cloud Incident Report

## Incident Summary

A sample GuardDuty finding identified suspicious activity within the AWS environment. The alert simulated a potential security incident involving AWS resources.

---

## Detection Source

- AWS GuardDuty
- CloudTrail
- Amazon S3

---

## Finding

**Finding Name:**
(Paste the finding title here)

**Severity:**
High / Medium / Low

**Resource:**
EC2 Instance / Container / Kubernetes Cluster

---

## Investigation

The GuardDuty alert was reviewed using the AWS Console.

The finding information included:

- Resource involved
- Finding type
- Severity
- Timestamp
- Recommended remediation

CloudTrail logging was enabled to capture AWS API activity.

---

## Indicators of Compromise (IOC)

- Suspicious API activity
- Unusual network communication
- Possible privilege escalation

---

## Impact

No production resources were affected because the incident used AWS sample findings for training purposes.

---

## Remediation

- Review CloudTrail logs
- Investigate affected resource
- Restrict unnecessary permissions
- Rotate compromised credentials if required
- Continue monitoring with GuardDuty

---

## Lessons Learned

This project demonstrated how to:

- Configure IAM securely
- Store files in Amazon S3
- Enable CloudTrail logging
- Detect threats with GuardDuty
- Investigate security findings