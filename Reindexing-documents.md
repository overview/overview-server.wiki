When Overview slices and dices your documents, it stores some parts of them in different places. The _authoritative_ data store is Postgres. We store text in a Lucene index for a speed boost; that is _derived_ data.

This page explains how to rebuild the Lucene data using the data in Postgres.

## Why reindex?

You may wish to reindex:

* If you had an unexpected failure and you aren't certain your Lucene data is correct
* If you want to perform an upgrade and this seems like an easy option

## Why _not_ reindex?

Reindexing can take a few hours, and it will slow down Overview noticeably.

That's all. In particular, reindexing does _not_ make Overview return incorrect results -- even while it's in progress.

## How to reindex: the "do it now" approach

First, run this SQL incantation:

```sql
INSERT INTO document_set_reindex_job
  (document_set_id, last_requested_at, started_at, progress)
SELECT id, created_at, NULL, 0.0
FROM document_set
WHERE NOT deleted
```

Then restart Overview. (More specifically: restart the Overview worker.)