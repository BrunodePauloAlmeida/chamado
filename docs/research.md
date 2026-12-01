# Research notes

Facts checked on 30 November 2026.

## Priority and SLA targets

- In ITIL practice, an incident's priority comes from two factors: its impact (how widely and deeply it affects the business) and its urgency (how quickly it must be resolved). An impact × urgency matrix maps each pair to a priority level, often P1 to P5.
- Each priority level carries targets for response and resolution, set by the organisation. Published examples differ. One reference matrix uses three impact and three urgency levels giving priorities 1 to 5. Its targets run from immediate response with a 1-hour resolution (critical) to a 1-day response with a 1-week resolution (very low).
- Another provider publishes targets per priority for acknowledgement, update and resolution: priority 1 is acknowledged in 15 minutes and resolved in 4 hours, measured at the 95th percentile.
- Targets are usually counted in business hours and calibrated to each organisation's service types and contracts.

Sources: IT Process Maps wiki, "Checklist Incident Priority"; InvGate, "ITIL Priority Matrix"; Insight, "Managed Services – Incident Service Levels"; PagerDuty, "Incident Priority Matrix".

## Queueing check

- Erlang C gives the probability of waiting and the mean wait for a queue with Poisson arrivals, exponential service and c servers (M/M/c). It is the reference the desk simulation is checked against, on the cases that meet those assumptions.

Source: standard queueing theory (M/M/c model).
