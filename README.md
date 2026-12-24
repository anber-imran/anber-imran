# Anber Imran

I’m interested in how AI products decide which data to trust. My current focus is learner activity, from raw events to the signals a tutor can use.

## Featured project · [LearnStream](https://github.com/anber-imran/LearnStream)

A learner answers six questions offline. The device reconnects, sends the answers out of order, then retries the upload. Which five answers should a tutor use?

LearnStream uses event time to choose the window and immutable IDs to catch retries. A conflicting answer goes into quarantine for investigation.

[Run the demo](https://github.com/anber-imran/LearnStream#quick-start) · [Explore the SQL](https://github.com/anber-imran/LearnStream/blob/main/pipeline.py) · [Read the tests](https://github.com/anber-imran/LearnStream/blob/main/test_pipeline.py)

**Working with** Python, SQL, PostgreSQL, Kafka and MongoDB.

**Next question** How much does an index improve the time it takes to retrieve a single learner’s recent history as the event table grows?
