## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <doclist>: { docids: [ ... ], n: 53 }
    <tag>: { id: 13, name: "foo", count: 57, doclist: <doclist> } (The ID is to avoid repeating strings)
    <tagcount>: { id: 13, count: 32 }
    <document>: { id: "...", title: "...", tagids: [ ... ] } 
    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], tagcounts: [ <tagcount>, ... ], description: "..." }
    <selection>: { tagids: [ ... ], nodeids: [ ... ], docids: [ ... ] }

## API (mostly within /documentsets/[id])

    GET /root
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ] }

    GET /nodes?root=ROOT&minsize=MINSIZE&depth=DEPTH
    => { nodes: [ <node>, ... ], documents: [ <document>, ... ] }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /documentset/:id/tags/:tag/add?tags=...&nodes=...&documents=... (POST parameters)
     => { id: 88, numAdded: 4, numTotal: 13 }
    POST /documentset/:id/tags/:tag/remove?tags=...&nodes=...&documents=... (POST parameters)
    => { id: 88, numRemoved: 4, numTotal: 9 }

    DELETE /documentset/:id/tags/:tag 
    => ?

    POST /tags/:tag/node-counts?nodes=... (it should be GET, but the URL would be too long)
    => [ 1, 10000, 2, 2321, 3, 3124 ] (pairs of nodeid -> count)