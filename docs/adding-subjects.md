# Adding Subjects

1. Edit `agent-research-event-bus/config/pipelines.json`.
2. Add an entry under `subjects`.
3. Include source-specific query strings for `web` and/or `linkedin`.
4. Run validation:

```bash
cd /home/hermoine/agent-research-event-bus
python3 -m json.tool config/pipelines.json >/dev/null
python3 -m pytest -q
git diff --check
```

5. Commit and push.

Subjects are picked up by the next daily harvest automatically.
