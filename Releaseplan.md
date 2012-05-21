# Steps to (approximately) replicate prototype functionality
Roughly week-long iterations?

## Document set viewer
* Use DocumentCloud "project" as initial definition of document set
* Allow user to select a DC project
* Display list of document titles in left pane, view of currently selected document in right pane.
* Do this using DC embed codes, or DC javascript library  

## Document import and NLP
* Given a "document set," import the text and build the vector space
* Grab text from document set source (initially DocumentCloud -- we should build a thin abstraction here)
* Replicate (re-implement) Ruby lexing and TF-IDF functionality
* Use top document terms instead of document title in document lsit

## Build tree
* Move DiscoTree Java code over from prototype
* UI for displaying tree
* UI for selecting specific nodes

## Do MDS layout

## Tagging