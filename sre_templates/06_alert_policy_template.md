# Alert Policy Template

## Scope

- Service: <service_name>
- Environments: <prod/staging/etc>
- Owner team: <team_name>

## Alert Philosophy

- Page only for actionable and user-impacting signals
- Tickets/chat for non-urgent or informational signals
- Keep noise low to protect on-call focus

## Severity Definitions

| Severity | Definition | Expected Response |
|---|---|---|
| P1 | Critical user impact | Immediate page |
| P2 | Significant degradation | Fast response |
| P3 | Minor issue/risk | Business hours |

## Alert Inventory

| Alert Name | Signal | Threshold | Window | Severity | Routing |
|---|---|---|---|---|---|
| <name> | <metric/log> | <value> | <duration> | <P1/P2/P3> | <oncall/team> |

## Burn-Rate Alerts

| SLO | Fast Burn | Slow Burn | Action |
|---|---|---|---|
| <slo_name> | <rule> | <rule> | <playbook_ref> |

## Suppression and Mute Rules

- Planned maintenance windows
- Known one-off events
- Auto-expiry requirements for mute rules

## Alert Quality Review

- Weekly alert noise review
- Targets: precision, recall, MTTA, false-positive rate
