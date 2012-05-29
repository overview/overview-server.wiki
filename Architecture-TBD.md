Things to consider. Not all of these will be features, but, if possible, we'd like our designs to keep our options open

## Document sets
* what would a document access API look like?
* how do we handle document set changes?
* what would be needed to handle a real-time stream of docs?

## UI
* how do we aggregate/simplify millions of documents in the visualization?
* how do we transfer the visualization data efficiently (in parts) to client? Caching, level of detail, etc.

## Analytics
* how should we store document vectors? (what type of DB etc.)
* can we connect to pre-existing search indices to avoid producing our own vectors? (e.g. Solr, Windows Search)
* plug-in language processing and visualizations. Or a modular authoring language? (UIMA based?)

## Security
* Access control model
* best practices for secure web apps? What does this mean for us?

## Staging and Testing
* what kinds of tests? unit, browser automation...? 
* what do we use for a testing DB? Periodic replication of production DB?

## Installation
* how would someone run Overview behind their firewall? How can we make this easy?