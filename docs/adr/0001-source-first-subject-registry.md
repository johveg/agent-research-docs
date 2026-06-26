# ADR 0001: Source-first subject registry

## Decision

Use one source harvest event per source, and loop subjects sequentially inside the source worker.

## Rationale

This keeps web and LinkedIn parallel while allowing each source to handle its own pacing, login/session needs, and capture semantics.
