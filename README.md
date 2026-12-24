# Anber Imran

I build Python and SQL pipelines for learning applications. My projects explore how to keep a tutor’s source material current, detect unreliable scores and handle duplicate learner activity.

## [Data Quality Monitor with PostgreSQL](https://github.com/anber-imran/data-quality-monitor-postgres)

**What if every score is valid but the class average falls from 80 to 41?** This monitor compares new CSV exports with recent passing batches. It flags unexpected shifts, isolates invalid records and preserves the last trusted snapshot for downstream queries.

Python · PostgreSQL · SQL views · Docker · GitHub Actions

[Run the demo](https://github.com/anber-imran/data-quality-monitor-postgres#quick-start) · [Investigate an alert](https://github.com/anber-imran/data-quality-monitor-postgres#investigate-an-alert) · [Read the validation rules](https://github.com/anber-imran/data-quality-monitor-postgres/blob/main/quality.py)

## [RAG Search with PostgreSQL](https://github.com/anber-imran/rag-search-postgres)

**What happens when a course policy changes?** Edit the quiz retry window in a sample handbook and see the new rule appear in search. The pipeline updates changed documents, removes stale passages and keeps the previous index available if a scan fails.

Python · PostgreSQL · pgvector · FastAPI · Docker

[Run the demo](https://github.com/anber-imran/rag-search-postgres#quick-start) · [Read the ranking SQL](https://github.com/anber-imran/rag-search-postgres/blob/main/search.sql) · [Inspect the tests](https://github.com/anber-imran/rag-search-postgres/blob/main/test_rag.py)

## [LearnStream](https://github.com/anber-imran/LearnStream)

**What happens when an offline quiz syncs twice?** LearnStream orders answers by event time, ignores retries and quarantines conflicting records before calculating recent accuracy.

Python · Kafka · PostgreSQL · MongoDB

[Replay an incident](https://github.com/anber-imran/LearnStream#replay-an-incident) · [Explore the pipeline](https://github.com/anber-imran/LearnStream/blob/main/pipeline.py) · [Read the cold-start investigation](https://github.com/anber-imran/LearnStream#debugging-a-cold-start-failure)
