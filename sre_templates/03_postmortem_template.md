# Incident Postmortem Template

## Incident Summary

| Field | Value |
|---|---|
| Incident ID | <id> |
| Title | <short_title> |
| Date | <yyyy-mm-dd> |
| Severity | <sev1/sev2/sev3> |
| Duration | <start-end and total> |
| Incident Commander | <name> |
| Scribe | <name> |
| Status | Draft / Reviewed / Closed |

## Customer Impact

- Affected users
- User-visible symptoms
- Error rate/latency impact
- Revenue or business impact (if known)

## Detection

- How detected (alert, ticket, manual)
- Detection delay
- Why existing detection did/did not work

## Timeline (UTC)

| Time | Event |
|---|---|
| <hh:mm> | <event> |

## Root Cause Analysis

- Primary root cause
- Contributing factors
- Trigger condition
- Why protections failed

## What Went Well

- <item>

## What Went Poorly

- <item>

## Corrective Actions

| ID | Action | Owner | Priority | Due Date | Status |
|---|---|---|---|---|---|
| A-1 | <action> | <owner> | P0/P1/P2 | <yyyy-mm-dd> | Open |

## Prevention and Learnings

- Monitoring changes
- Alert tuning changes
- Runbook/process changes
- Architecture changes

## Approval

| Role | Name | Date |
|---|---|---|
| Incident Commander | <name> | <yyyy-mm-dd> |
| Service Owner | <name> | <yyyy-mm-dd> |
| SRE Lead | <name> | <yyyy-mm-dd> |
