# Runbook: Failed Capture

1. Locate the source worker state directory for the harvest run.
2. Read `state.json`, stdout/stderr logs, and request event.
3. Check whether subject-level `capture.completed` events were emitted before failure.
4. Treat optional postprocess failure separately from critical capture failure.
