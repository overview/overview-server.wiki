## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <doclist>: { docids: [ ... ], n: 53 }
    <tag>: { id: 13, name: "foo", count: 57, doclist: <doclist> } (The ID is to avoid repeating strings)
    <document>: { id: "...", title: "...", tagids: [ ... ] } 
    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], tagcounts: { "17": 32, ... }, description: "..." }
    <selection>: { tagids: [ ... ], nodeids: [ ... ], docids: [ ... ] }

## API (mostly within /documentsets/[id])

    GET /root
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ] }

    GET /nodes?root=ROOT&minsize=MINSIZE&depth=DEPTH
    => { nodes: [ <node>, ... ], documents: [ <document>, ... ] }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /documentset/:id/tags/:tag/add?tags=...&nodes=...&documents=... (POST parameters)
     => { num_added: 4, tag: { id: 88, count: 13, doclist: <doclist> }, documents: [ <document>, ... ] }
    POST /documentset/:id/tags/:tag/remove?tags=...&nodes=...&documents=... (POST parameters)
    => { num_removed: 4, tag: { id: 88, count: 9, doclist: <doclist> }, documents: [ <document>, ... ] }

    DELETE /documentset/:id/tags/:tag 
    => ?

    POST /tags/:tag/node-counts?nodes=... (it should be GET, but the URL would be too long)
    => [ 1, 10000, 2, 2321, 3, 3124 ] (pairs of nodeid -> count)