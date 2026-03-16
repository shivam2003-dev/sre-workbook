# Incident Response Template

## Activation

- Incident ID: <id>
- Severity: <sev1/sev2/sev3>
- Start Time (UTC): <time>
- Incident Commander: <name>
- Communications Lead: <name>
- Operations Lead: <name>

## Initial Triage (First 10 Minutes)

- Confirm customer impact
- Confirm blast radius
- Declare incident channel
- Freeze risky deploys
- Assign roles and begin timeline

## Investigation Checklist

- Recent deploys checked
- Dependency health checked
- Infrastructure health checked
- Error budget burn checked
- Known issue database checked

## Mitigation Plan

- Immediate containment action
- Safe rollback plan
- Validation criteria
- Communication cadence

## Communications

| Time (UTC) | Audience | Message | Owner |
|---|---|---|---|
| <hh:mm> | Internal | <status> | <owner> |

## Recovery Criteria

- Error rates return to baseline
- Latency returns to baseline
- Data integrity validated
- Backlog drains

## Exit Criteria

- Incident resolved
- Monitoring stable for <duration>
- Postmortem owner assigned
- Follow-up actions created
