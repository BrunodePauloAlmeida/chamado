# Chamado

**An IT help desk where people open tickets with photos. An SLA engine tracks every deadline in business hours, and a scheduler assigns technicians and on-site visits so that as many tickets as possible close within their target.**

A user opens a ticket ("chamado"), describes the problem and attaches photos. A technician picks it up, often on a phone at another site, works on it and closes it with a photo of the fixed result. A small ticket app is easy. Chamado is about what makes help desks hard at scale:
- deadlines counted correctly across holidays, sites and paused periods;
- the right technician sent to the right place at the right time;
- the numbers a manager needs to decide how many technicians are enough.

## The hard problem

1. **Event-sourced tickets.** Every change is an event. A ticket's state is rebuilt from its events, and the full audit trail can answer "who changed what, when".
2. **SLA engine.** Priority comes from an impact × urgency matrix, with response and resolution targets per priority. Clocks count business hours from per-site calendars (opening hours, national and local holidays, time zones). They pause while waiting for the user and resume afterwards, and they predict a breach before it happens.
3. **Assignment and scheduling.** Technicians have skills, shifts and a home site. On-site visits need travel time between sites. The scheduler minimises weighted breaches and travel with a mixed-integer model for small cases and heuristics for the full day. It re-plans when a new urgent ticket arrives.
4. **Desk simulation.** A discrete-event simulation of arrivals, work times and shifts sizes the team. It is checked against Erlang C on the cases where the formula applies.
5. **Photos and offline use.** Photo upload with resizing and removal of location metadata, before and after pairs, and an installable web app for technicians that works offline and syncs each change exactly once.
6. **Three views:** requester, technician (mobile) and manager (queues, SLA risk, team load).

## How it is checked

- SLA clocks are tested on a table of cases worked out by hand: holidays, weekends, pauses, several sites and time zones.
- Replaying the event log must give exactly the stored state.
- The scheduler is compared with an exact model on small instances and with first-come-first-served dispatch in simulation.
- The simulation is compared with Erlang C.
- Offline sync is tested with Playwright: create and edit while offline, reconnect, and check for no duplicates and no losses.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

All tickets, users, sites and photos are generated. No real company data and no real people.

## Rules this project follows

- Every SLA rule has a test case with its expected deadline to the second.
- Stored photos never keep location metadata.
- No machine learning: rules, optimisation and simulation.

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, FastAPI, SQLite (PostgreSQL later), HiGHS (`highspy`), Pillow for images, and a TypeScript front end with a service worker. Playwright runs the browser tests.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
