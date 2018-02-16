Overview is built to search documents. The feature list keeps growing; at the time of writing, we support:

* Tag search
* ViewFilter search (i.e., search-by-plugin)
* Full-text search with [phrase searches, fuzzy searches and boolean operations](https://blog.overviewdocs.com/2015/05/29/overviews-search-syntax/), [metadata search](https://blog.overviewdocs.com/2017/06/21/search-in-your-fields/), [notes search](https://blog.overviewdocs.com/2017/07/18/add-notes-to-documents/) and search of document text and title
* [regular-expression search](https://blog.overviewdocs.com/2017/08/08/regular-expression-search/) of the document's full text
* [sort results by metadata](https://blog.overviewdocs.com/2017/07/21/sort-by-metadata/) in addition to the default, document title

This document explains how Overview's search works in broad strokes; then it explains why we couldn't find a pre-existing solution for these problems.

# The Search Steps

[The main algorithm](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/backend/DocumentSelectionBackend.scala#L237-L277) converts a SelectionRequest into a Selection. (We'll define those soon.) It goes like this:

1. Parse the `SelectionRequest` from the HTTP request
1. Check Redis for an existing Selection (result), and return it if it exists
1. Branch out to individual services to find DocumentIdSets:
    1. Query Postgres with tags
    1. Query Lucene with full-text
    1. Query each ViewFilter
1. Intersect all results to find the definitive DocumentIdSet
1. Sort the DocumentIdSet
1. Cache the resulting `Selection` in Redis

## 1. Parse the SelectionRequest

First, understand a distinction:

* a [SelectionRequest](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/models/SelectionRequest.scala) is a user's request: for instance, `(tags A and B) AND (full-text query "foo")`. It is calculated synchronously (without communicating with any other service). This is the _input_ of the search engine.
* a [Selection](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/models/Selection.scala) is the search result. This is the _output_ of the search engine. It includes:
    * a [DocumentIdList](https://github.com/overview/overview-server/wiki/Document-Lists-and-Where-They%27re-Stored#documentidlist-0-10m-document-ids-in-order).
    * a list of [SelectionWarnings](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/models/SelectionWarning.scala) from various search engines.
    * an ID (a [UUID])(https://en.wikipedia.org/wiki/Universally_unique_identifier)

We [parse](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/SelectionHelpers.scala#L32) the SelectionRequest from HTTP `GET` query parameters or `POST` form data. The most complex part is the [Query parser](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/common/src/main/scala/com/overviewdocs/query/QueryParser.scala), which generates the [Query](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/common/src/main/scala/com/overviewdocs/query/Query.scala) we send to Lucene. The `Query` is a tree structure of arbitrary depth (to handle `(A OR (B AND C))`-type queries).

The definitive list of valid search queries is in [QueryParserSpec.scala](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/common/src/test/scala/com/overviewdocs/query/QueryParserSpec.scala).

If query-parsing fails, we return that error to the user. Otherwise ... now we have a `SelectionRequest`!

*Future directions*: currently, the `Query` is one part of the search. Originally, it was the part which was sent to the search index. Now, it also handles regular-expression search. Someday, it may encompass _all_ aspects of the search.

# 2. Check Redis for an existing Selection

We have two different code paths that query Redis:

1. [SelectionHelpers.selectFast()](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/SelectionHelpers.scala#L111-L130) applies if the user supplies a `selectionId`. If `selectionId` is set, `selectFast()` queries Redis for the Selection and returns the result: either "not found" or the `Selection`.
1. [SelectionHelpers.selectSlow()](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/SelectionHelpers.scala#L132-L143) applies as long as the user does not pass `?refresh=true`. It [hashes](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/backend/SelectionBackend.scala#L185-L192) the `SelectionRequest` and [asks Redis](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/backend/SelectionBackend.scala#L111) for a `selectionId` matching the hash. If the `selectionId` exists, [the Selection is valid](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/backend/SelectionBackend.scala#L185-L192) and gets returned. Otherwise, we run the actual query engine.

# Off-the-shelf software won't solve these problems

We deliberated for years and finally abandoned [ElasticSearch](https://www.elastic.co/products/elasticsearch) (and its obvious competitor, [Postgres full-text search](https://www.postgresql.org/docs/10/static/textsearch.html)). They had restrictions we couldn't accept.

Don't get us wrong: Overview hasn't reinvented full-text search. It uses [Lucene](http://lucene.apache.org/), which is the same backend ElasticSearch uses. (PostgreSQL uses the same algorithms, too.) Overview differs in where it stores its data and what it queries. The underlying algorithms are identical.

(We link to ElasticSearch documentation throughout this page because their documents are fantastic.)

## 1. We need an index per document set

ElasticSearch and PostgreSQL are both built to house One Big Database. All the documents go to the same place. That assumption simplifies their wonderful replication and distributed-search features. But the same assumption disqualifies them for Overview's data.

Off-the-shelf software won't work properly with one index per document set:

* In ElasticSearch, each search index requires running processes. It's [inefficient](https://www.elastic.co/blog/found-sizing-elasticsearch#index-per-user) and will run up against operating-system limits such as maximum number of children or file descriptors per process.
* In PostgreSQL, using an arbitrary number of indexes on a table makes `INSERT` arbitrarily slow (because each `INSERT` is checked against each index); using an arbitrary number of tables makes [everything](https://www.postgresql.org/message-id/18728.1027611113%40sss.pgh.pa.us) arbitrarily slow. 

Here's why the One Big Index approach doesn't work for Overview.

### 1a. One index has too many terms

Full-text search stores documents the way a textbook's index stores pages. It finds all the _terms_ (words) in the document, and then writes an index: `dog` appears in documents 3, 5, and 8, for instance; and `doll` appears in documents 2, 3 and 6.

When you search for `do*`, the search engine walks through the index, collecting all _terms_ that match `do*`. In this example, it finds `dog` and `doll`. This is called [multi-term rewrite](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-term-rewrite.html). The search becomes `dog OR doll`. The engine adds up both lists of document IDs and returns the result: documents 2, 3, 5, 6 and 8.

What happens if you index 100,000,000 terms? Well, a whole lot of terms start with `do*`. That makes queries awfully slow.

[OCR](https://en.wikipedia.org/wiki/Optical_character_recognition) often produces thousands of garbage terms per document. With the One Big Index approach, those garbage terms slow down every query -- even queries of completely-different document sets.

Overview solves this problem by creating one index per document set. When you search a document set in Overview, your search won't consider terms from other users' documents.

### 1b. One index has too many fields

Overview supports user-specified "Fields". (They're sometimes called "Metadata fields.") Each field the user creates is indexed as text.

Search indexes aren't built to handle a crazy number of fields. In ElasticSearch, the default limit is [1,000](https://github.com/elastic/elasticsearch/pull/17357). With One Big Index, every Field in every document set counts against this limit.

Overview solves this problem by creating one index per document set. When you add a field to a document set in Overview, other document sets aren't affected.

### 1c. Reindexing is too slow

When Overview gets a new search feature, we reindex all document sets. At the time of writing, reindexing takes hours. What happens while reindexing is happening?

ElasticSearch's [index aliases](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-aliases.html) let us index to new data structures in the background and then flip a switch when the task is done. But even this takes days of planning.

Overview's solution is neater: delete all search indexes. It works because each document set gets its own index -- and so it takes only a few seconds to reindex a document set.

Overview [schedules](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/web/app/controllers/backend/SearchBackend.scala#L85-L98) the most-recently-searched DocumentSets' [reindex jobs](https://github.com/overview/overview-server/blob/4b6b186d0a867ff0e55a5d184dbed67dfbd29229/worker/src/main/scala/com/overviewdocs/background/reindex/Reindexer.scala#L67-L76) first. If a user searches a DocumentSet that does not yet have an index, Overview will tell the user to re-run the search in a few seconds. At worst, reindexing can force a currently-online user or two to wait a few seconds. On the flipside, system administrators (and `overview-local` users) needn't consider deployments or backups when Overview gains a new search feature.

### 1d. One index shares term vectors (which may matter in the future)

Today, Overview's doesn't sort search results by (relevance)[https://www.elastic.co/guide/en/elasticsearch/guide/current/relevance-intro.html] (how important each found document is, with respect to the search terms). And today, Overview doesn't expose a document set's [term  vectors](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-termvectors.html) (its counts of how often a term appears).

But these features seem like plausible directions Overview may take. One Big Index would make them impossible.

## Regular-expression search is special

Regular-expression search works by scanning all the text of every document in a document set. ElasticSearch won't do this. (ElasticSearch's [Regexp](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-regexp-query.html) matches _terms_, not text.) PostgreSQL does, but it explicitly recommends [against](https://www.postgresql.org/docs/current/static/functions-matching.html) allowing end users to write regular expressions, since an erroneous (or malicious) search could take Overview offline.

Overview uses [re2j](https://github.com/google/re2j) so a single user can't disable the Overview web server.

A plausible future speedup would be to compile [re2](https://github.com/google/re2/) as a PostgreSQL extension. This would speed up searches considerably, but it would make deployment more complex.