# Error Budget Policy Template

## Document Metadata

| Field | Value |
|---|---|
| Policy Name | <policy_name> |
| Service Name | <service_name> |
| Author | <name> |
| Date | <yyyy-mm-dd> |
| Reviewers | <names> |
| Approvers | <names> |
| Revisit Date | <yyyy-mm-dd> |
| Evaluation Window | Rolling 28 days |

## Goals

- Protect users from repeated SLO misses
- Balance delivery speed and reliability
- Define objective release rules

## Non-Goals

- Not a punishment mechanism
- Not a replacement for incident response

## SLO Miss Policy

### If SLO Is Being Met

- Continue releases according to normal policy

### If Error Budget Is Exhausted

- Freeze non-critical changes
- Allow only P0 fixes and security patches
- Prioritize reliability work until back within budget

## Exceptions

- Company-wide incident outside team control
- Explicitly out-of-scope traffic consumed budget
- Dependency outage where owning team is already in freeze

## Escalation Path

1. Service Owner + SRE Lead
2. Engineering Manager
3. Director/CTO

## Review Cadence

- Weekly: budget burn check
- Monthly: policy effectiveness review
- Quarterly: thresholds and exception criteria refresh
