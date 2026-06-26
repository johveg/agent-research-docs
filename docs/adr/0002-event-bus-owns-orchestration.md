# ADR 0002: Event bus owns orchestration

## Decision

The OPS event bus owns fan-out, join/barrier, normalization routing, vector/postprocess routing, and book pipeline triggering.

## Rationale

Source repos remain producer-only and do not run optional downstream work inline.
