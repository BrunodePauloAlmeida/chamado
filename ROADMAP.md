# Roadmap

## Where this is going

A help desk that a company with several sites could run: correct deadlines, a dispatch plan that beats "take the oldest ticket", and a simulation that answers "how many technicians do we need".

## Constraints

- The workspace desktop has no internet. Holiday calendars are stored as data files in the repo, with their source.
- Everything is generated: users, tickets, sites and photos.
- About 4 CPU cores. Re-planning must fit in seconds, not minutes.

## Phases

### 1. Tickets as events
- [ ] Event types and the ticket state machine (new, assigned, in progress, waiting for user, resolved, closed, reopened)
- [ ] Event store in SQLite; state rebuilt by replay; snapshots
- [ ] Audit queries; replay equals stored state on generated histories

### 2. SLA engine
- [ ] Impact × urgency matrix to priority; targets per priority (configurable)
- [ ] Business calendars per site: hours, national and local holidays, time zones
- [ ] Pause and resume; response and resolution clocks; breach time prediction
- [ ] Hand-worked test table, deadline to the second

### 3. API and photos
- [ ] FastAPI endpoints for requester, technician and manager
- [ ] Photo upload, resize, location metadata removal, before and after pairs

### 4. Scheduling
- [ ] Technicians: skills, shifts, home site; travel times between sites
- [ ] Exact MILP for small instances (assignment, order and visit times)
- [ ] Heuristic for the full day: greedy by breach risk, then local search; re-plan on arrival
- [ ] Comparison with the exact model and with first-come-first-served dispatch

### 5. Simulation
- [ ] Discrete-event simulation of arrivals, work times, shifts and visits
- [ ] Erlang C check on single-skill, single-site cases
- [ ] Staffing curve: breaches against team size

### 6. Offline technician app
- [ ] Service worker, IndexedDB queue, idempotent sync with event ids
- [ ] Playwright tests: offline edits, reconnect, conflicts with edits on the server

### 7. Views
- [ ] Requester page, technician mobile page, manager dashboard with SLA risk

## Done means

- At least 200 hand-worked SLA cases (holidays, weekends, pauses, 3 sites in 2 time zones) give the expected deadlines to the second.
- Replaying 1,000,000 generated events reproduces the stored state of every ticket exactly.
- The scheduler matches the exact MILP optimum on at least 95% of 300 small instances and is within 5% on the rest.
- For a full day (50 technicians, 2,000 open tickets, 10 sites), re-planning takes under 30 seconds. In simulation, breaches fall by at least 30% against first-come-first-served dispatch.
- Simulated mean wait matches Erlang C within 3% on a grid of at least 50 cases.
- 1,000 randomised offline-sync runs in Chrome end with every change applied exactly once.
- No stored photo keeps location metadata (checked on every test upload).

## Open decisions

- Default SLA targets per priority, and whether they differ by service.
- Which holiday sources to transcribe (national, state, city).
- How to weigh breaches of different priorities in the objective.
- SQLite only, or PostgreSQL for the event store.

## Later

- Knowledge base linked to resolved tickets.
- Problem management: grouping repeated incidents.
