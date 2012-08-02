## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <doclist>: { docids: [...], n: 53 }
    <tag>: { id: "foo", count: 57, doclist: <doclist> }
    <taglist>: { full: [ "...", ... ], partial: [ "...", ... ] } (not <tag>s: tagids)
    <document>: { id: "...", title: "...", tagids: [...] } 
    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], taglist: <taglist>, description: "..." }
    <selection>: { tags: [ "...", ... ], nodeids: [ ... ], docids: [ ... ] }

## API (mostly within /documentsets/[id])

    GET /root
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ] }

    GET /nodes?root=ROOT&minsize=MINSIZE&depth=DEPTH
    => { nodes: [ <node>, ... ], documents: [ <document>, ... ] }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /tags/:tag?tags=...&nodes=...&documents=... (POST parameters)
    DELETE /tags/:tag?tags=...&nodes=...&documents=... (POST parameters)
    => { id: 88, count: 3 }

    DELETE /tags/:tag will remove the tag from the database, since no selection is specified.
    DELETE /tags/:tag?tags=[tagid] will remove the tag from all documents, but leave it in the database (since a selection is specified).