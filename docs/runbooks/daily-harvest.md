# Runbook: Daily Harvest

1. Check root harvest cron in the ops profile.
2. Check event bus inbox/processed/error directories.
3. Confirm `source_harvest.requested` events for `web.harvest` and `linkedin.harvest`.
4. Confirm source workers emit `source_harvest.completed`.
5. Confirm join emits `corpus.ready`.
