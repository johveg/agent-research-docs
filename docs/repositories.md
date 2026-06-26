# Repositories

## Target naming convention

All repos use the `agent-research-*` prefix.

## Target repo map

| Repo | Responsibility |
| --- | --- |
| `agent-research-docs` | Main documentation, architecture, repo map, runbooks, ADRs. |
| `agent-research-event-bus` | Durable OPS event bus, source fan-out, join/barrier, dispatch contracts. |
| `agent-research-web-source` | Web/Brave search source capture and sanitized web artifacts. |
| `agent-research-linkedin-source` | LinkedIn persistent-browser capture and sanitized LinkedIn artifacts. |
| `agent-research-ops-config` | Hermes ops profile scripts, cron snapshots, deployment/sync config. |
| `agent-research-book-pipeline` | Corpus-to-book production, publication gates, human approval workflow. |

## Legacy repo names

| Old | New |
| --- | --- |
| `ops-event-bus` | `agent-research-event-bus` |
| `openclaw-hermes-web-watch` | `agent-research-web-source` |
| `linkedin-24h-watch` | `agent-research-linkedin-source` |
| `hermes-ops-config` | `agent-research-ops-config` |
| `terefohealreboa` | `agent-research-book-pipeline` |
