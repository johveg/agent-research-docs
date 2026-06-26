# ADR 0003: Source capture repos are producers

## Decision

Source capture repos capture, sanitize, commit/push artifacts, and emit source/capture completion events. They do not own vector DB, reports, synthesis, or book-production orchestration.
