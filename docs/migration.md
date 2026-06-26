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

## Migration execution status

The GitHub repos have been renamed to the `agent-research-*` convention. Local checkouts have been moved to the new paths with legacy symlinks left in place for compatibility. Event bus, source capture repos, ops config, and selected book-pipeline operational paths have been updated to use the new names.

Keep compatibility symlinks until multiple daily harvests have completed successfully.
