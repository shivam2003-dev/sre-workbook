# Capacity Planning Template

## Scope

- Service: <service_name>
- Planning horizon: <quarter/year>
- Owner: <name>

## Demand Forecast

| Metric | Current | Forecast | Growth Driver |
|---|---|---|---|
| QPS | <value> | <value> | <driver> |
| Storage | <value> | <value> | <driver> |
| Throughput | <value> | <value> | <driver> |

## Current Capacity and Limits

| Resource | Current Usage | Safe Limit | Headroom |
|---|---|---|---|
| CPU | <value> | <value> | <value> |
| Memory | <value> | <value> | <value> |
| Disk | <value> | <value> | <value> |

## Risk Assessment

- Single points of saturation
- Dependency bottlenecks
- Regional failover risk

## Plan

| Action | Owner | ETA | Expected Benefit |
|---|---|---|---|
| <action> | <owner> | <date> | <benefit> |

## Trigger Thresholds

- Scale-up trigger
- Cost guardrails
- Emergency capacity trigger

## Review

- Monthly capacity check
- Quarterly model refresh
