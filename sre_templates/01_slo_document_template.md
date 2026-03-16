# SLO Document Template

## Document Metadata

| Field | Value |
|---|---|
| Service Name | <service_name> |
| Author | <name> |
| Date | <yyyy-mm-dd> |
| Reviewers | <names> |
| Approvers | <names> |
| Approval Date | <yyyy-mm-dd> |
| Revisit Date | <yyyy-mm-dd> |
| SLO Window | Rolling 28 days |

## Service Overview

- What the service does
- Critical user journeys
- Dependencies
- Out of scope

## SLIs and SLOs

### API

| SLI | Definition | Target |
|---|---|---|
| Availability | successful requests / total requests | <target_%> |
| Latency (good) | requests <= <threshold_1> / total requests | <target_%> |
| Latency (acceptable) | requests <= <threshold_2> / total requests | <target_%> |

### Data Pipeline

| SLI | Definition | Target |
|---|---|---|
| Freshness | reads from recent data / all reads | <target_%> |
| Correctness | correct outputs / sampled outputs | <target_%> |
| Completeness | successful full runs / all runs | <target_%> |

## Rationale

- Why these SLIs were selected
- Why thresholds are realistic
- Historical baseline summary
- Assumptions and caveats

## Error Budget

- Per objective: error_budget = 100% - SLO
- Freeze trigger criteria
- Burn-rate alerts and actions

## Reporting and Review

- Dashboard links
- Weekly review owner
- Monthly reliability review date
