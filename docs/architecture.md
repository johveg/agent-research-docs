# Architecture

## Pattern

Agent Research uses a source-first subject-registry pattern.

```text
cron/root kickoff
  -> daily_harvest.requested
  -> request_source_captures
  -> source_harvest.requested per source
  -> one source worker per source
  -> sequential subject loop inside each source worker
  -> capture.completed per subject
  -> source_harvest.completed per source
  -> daily_harvest_join
  -> corpus.ready
  -> book pipeline
```

## Design principles

- Cron only guarantees kickoff.
- The event bus owns orchestration, fan-out, join/barrier, and downstream routing.
- Source capture repos are pure producers.
- Web and LinkedIn run in parallel.
- Each source owns its own ordered subject loop.
- Adding subjects is a config change in the event bus subject registry.
- Old local paths may remain as compatibility symlinks during migration.
