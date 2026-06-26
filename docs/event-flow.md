# Event Flow

```text
daily_harvest.requested
  -> request_source_captures
  -> source_harvest.requested: web.harvest
  -> source_harvest.requested: linkedin.harvest

source workers:
  -> capture.completed per subject
  -> source_harvest.completed per source

join:
  source_harvest.completed web.harvest
  + source_harvest.completed linkedin.harvest
  -> corpus.ready
```

`corpus.ready` triggers the book-production pipeline.
