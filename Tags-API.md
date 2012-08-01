API to support:

    POST /tags/create?tag=...&selection=... (POST parameters)

    => { count: 3 }

This will be routed to DocumentListController.addTags(tags, treeId, nodeId, tagId, documentId) where tags is a comma separated string of tagnames. The other parameters define the selection of documents to which the tags are to be added. If tags don’t exist already, they will be created. If the selection is empty, nothing happens (new tags are not created).

QUESTIONS

1.1 should tags be passed in as a string, or as a list (ie.parsed in router)?
1.2 if list of tags is empty, what should happen?
1.3 are there limitations on the characters used in tags?
1.4 Will the addition of tags take long enough time that this call should be asynchronous?

ADAM's response

    POST /documentsets/:id/tags/:name?selection=...
    DELETE /documentsets/:id/tags/:name?selection=...

    => { count: 3 }

which is an improvement because:

* it follows REST rules, syntactically if not semantically; it's easy for a developer to guess (correctly) exactly what happens when these URLs are called.
* the REST rules imply a better controller layout: TagController.create(documentSetId, tagName, selection) and TagController.delete(documentSetId, tagName, selection)
* it removes questions 1.1-1.2.

1.3: Assume no. We may need to revisit this if the server forbids "%2f" ("/") from showing up in URLs. (Apache+Rails has serious problems with this kind of thing.)
1.4: What would we gain from making it async on the server side? Freeing up an HTTP connection? I don't think that will gain us anything, because it's the DB connection that's killing us.

DELETE /tags/...

    => { }

QUESTIONS

2.1 is this also part of DocumentListController, including selection parameters indicating which documents should have tags removed?
2.2 how are tags passed in? by name or by id?
2.3 do we need to delete tags no longer used on any documents from the database completely?

Adam's response

After the response to #1, only 2.3 applies. Yes, delete unused tags.

QUERY METHODS 

    GET /trees/:id/root 
    GET /trees/:id/nodes/:nodeId 

now includes tags in response (actual tag names)

    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ] }

and includes taglist for each node (tag ids)

    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], taglist: <taglist>, description: "..." }

and for each document

    <document>: { id: "...", title: "...", tagids: [...] }

QUESTIONS

3.1 what do taglists look like? wiki says { full: [“..”, …], partial: [“...”, …]} (if they’re ids, should they be returned as strings?)
3.2 Do we return all tagids/tags associated with each node/document, or just the tags for the first 10 documents? 
3.3 It seems like there will be a lot redundant information going across the wire (tags both in documents and ids), is this ok?

4. GET /documents/:id 

Also includes tagids in returned document

5. GET /trees/:id/documents (with selection criteria)

Now includes tagids as part of selection criteria, and in the returned documents



OVERALL QUESTIONS

10.1 In our design discussion, we said that tags would be Active Records (for which we sort of nominated Squeryl as the implementation method). Does this still make sense? It seems like tags will have lots of relationships with Documents and Nodes, which are not active records at the moment. Will Squeryl be able to handle relationships to objects that are not in its framework?
10.2 Do we need to associate tags with DocumentSets?
10.3 What new tables do we need? Can we get by with a tag table (columns: id, name, document_set_id) and a document_tag table?
10.4 What new queries will we need for selection/insert? (depends on the answers to the above).