# Anber Imran

I build data pipelines for learning applications with Python and SQL. I’m interested in two questions about AI tutors. Is the lesson still current? Can the tutor trust the learner’s activity history?

## [RAG Search with PostgreSQL](https://github.com/anber-imran/rag-search-postgres)

**What happens when a course policy changes?** Edit the quiz retry window in a sample handbook and see the new rule appear in search. The pipeline updates changed documents, removes stale passages and keeps the previous index available if a scan fails.

Python · PostgreSQL · pgvector · FastAPI · Docker

[Run the demo](https://github.com/anber-imran/rag-search-postgres#quick-start) · [Read the ranking SQL](https://github.com/anber-imran/rag-search-postgres/blob/main/search.sql) · [Inspect the tests](https://github.com/anber-imran/rag-search-postgres/blob/main/test_rag.py)

## [LearnStream](https://github.com/anber-imran/LearnStream)

**What happens when an offline quiz syncs twice?** LearnStream orders answers by event time, ignores retries and quarantines conflicting records before calculating recent accuracy.

Python · Kafka · PostgreSQL · MongoDB

[Replay an incident](https://github.com/anber-imran/LearnStream#replay-an-incident) · [Explore the pipeline](https://github.com/anber-imran/LearnStream/blob/main/pipeline.py) · [Read the cold-start investigation](https://github.com/anber-imran/LearnStream#debugging-a-cold-start-failure)
