# Migration: legacy names to agent-research names

## Strategy

1. Create `agent-research-docs` first.
2. Rename GitHub repos to `agent-research-*`.
3. Rename local directories.
4. Create old-name symlinks for compatibility.
5. Update hardcoded paths in configs/scripts/tests/live ops scripts.
6. Run tests and a root-event smoke test.
7. Keep symlinks until multiple daily harvests pass.

## Compatibility symlinks

Old paths should temporarily point to new paths:

```text
/home/hermoine/ops-event-bus -> /home/hermoine/agent-research-event-bus
/home/hermoine/openclaw-hermes-web-watch -> /home/hermoine/agent-research-web-source
/home/hermoine/linkedin-24h-watch -> /home/hermoine/agent-research-linkedin-source
/home/hermoine/hermes-ops-config -> /home/hermoine/agent-research-ops-config
/home/hermoine/terefohealreboa -> /home/hermoine/agent-research-book-pipeline
```
