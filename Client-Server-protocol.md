## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <doclist>: { docids: [ ... ], n: 53 }
    <tag>: { id: 13, name: "foo", color: "#01fa02", doclist: <doclist> } (The ID is to avoid repeating strings)
    <document>: { id: "...", title: "...", tagids: [ ... ], nodeids: [ ... ] } 
    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], tagcounts: { "17": 32, ... }, description: "..." }
    <search-result>: { id: 1, doclist: <doclist>, tagcounts: { ... }, query: "...", state: "(Complete|InProgress|Error)" }
    <selection>: { tags: [ ... ], nodes: [ ... ], documents: [ ... ], searchResults: [ ... ] } (all IDs)

## API (all within /documentsets/:id])

    GET /tree/nodes
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ], searchResults: [ <search-result>, ... ] }
    GET /tree/nodes/:id
    => { nodes: [ <node>, ... ], documents: [ <document>, ... ] }
    POST /tree/nodes/:id?description=... (POST parameters)
    => { node: <node> }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /tags/:tag/add?tags=...&nodes=...&documents=... (POST parameters)
    => { num_added: 4, tag: <tag>, documents: [ <document>, ... ] }
    POST /tags/:tag/remove?tags=...&nodes=...&documents=... (POST parameters)
    => { num_removed: 4, tag: <tag>, documents: [ <document>, ... ] }
    POST /tags/:tag?name=name2&color=#cabfd3 (POST parameters)
    => <tag>
    POST /tags/:tag/node-counts?nodes=... (it should be GET, but the URL would be too long)
    => [ 1, 10000, 2, 2321, 3, 3124 ] (pairs of nodeid -> count)
    DELETE /tags/:tag
    => { id: 4, name: "tag", color: "#cabfd3" }

    POST /searches?query=query (POST parameter)
    => Accepted, BadRequest or ServerError

    GET /search-results
    => [ <search-result>, <search-result>, ... ]