# Anber Imran

I build data systems for learning applications with Python and SQL. My projects explore what happens when lessons change, activity arrives late or a pipeline reports success while losing data.

## Data engineering projects

| Project | Engineering question | Stack |
|---|---|---|
| [MongoDB to PostgreSQL Sync](https://github.com/anber-imran/mongodb-postgres-sync) | Can a reporting database catch up after the worker crashes? | Python, MongoDB change streams, PostgreSQL |
| [PostgreSQL Query Benchmarks](https://github.com/anber-imran/postgres-query-benchmarks) | Which indexes help on a million quiz attempts? | PostgreSQL, EXPLAIN ANALYZE, Python |
| [Python Pipeline Incident Lab](https://github.com/anber-imran/python-pipeline-incident-lab) | How can a queue be empty when half the rows are missing? | Python, SQLite |
| [Data Quality Monitor](https://github.com/anber-imran/data-quality-monitor-postgres) | Should a batch pass when every score is valid but the average drops from 80 to 41? | PostgreSQL, Python, Docker |
| [RAG Search with PostgreSQL](https://github.com/anber-imran/rag-search-postgres) | How quickly does a revised lesson replace an outdated search result? | pgvector, FastAPI, Python |
| [LearnStream](https://github.com/anber-imran/LearnStream) | Which five answers count when an offline quiz syncs twice? | Kafka, Python, PostgreSQL, MongoDB |

## Three ways to explore the work

- **Inspect a recovery test.** [Interrupt the sync worker before commit](https://github.com/anber-imran/mongodb-postgres-sync/blob/main/test_sync.py) and check whether the destination row and resume token roll back together.
- **Compare query plans.** In a [million-row benchmark](https://github.com/anber-imran/postgres-query-benchmarks#measured-results), PostgreSQL used indexes for two selective queries and ignored a 30 MiB index for the full-table summary.
- **Debug an incident.** Run [the checkpoint drill](https://github.com/anber-imran/python-pipeline-incident-lab#quick-start) in blind mode. Compare the queue depth with the stored results before revealing the cause.
