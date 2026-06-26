# Agent Research

Agent Research is a source-first, event-driven research harvesting and book-production system.

The system runs a daily root harvest event, fans out to source harvesters such as web and LinkedIn, loops over a central subject registry inside each source, joins source completion events, and then triggers corpus/book-production stages.

## Repository map

- `agent-research-docs` — system documentation, architecture, migration inventory, runbooks, ADRs.
- `agent-research-event-bus` — durable event bus, source fan-out, source completion join, `corpus.ready` routing.
- `agent-research-web-source` — public web/Brave search source capture.
- `agent-research-linkedin-source` — LinkedIn persistent-browser source capture.
- `agent-research-ops-config` — Hermes ops profile scripts, cron snapshots, deploy/sync config.
- `agent-research-book-pipeline` — corpus-to-book production pipeline and publication gates.

## Current high-level flow

```text
daily_harvest.requested
  -> web.harvest source_harvest.requested
       -> source worker loops enabled subjects
       -> source_harvest.completed
  -> linkedin.harvest source_harvest.requested
       -> source worker loops enabled subjects
       -> source_harvest.completed

web.harvest completed + linkedin.harvest completed
  -> corpus.ready
  -> book pipeline
```

See `docs/architecture.md` and `docs/repositories.md` for details.
