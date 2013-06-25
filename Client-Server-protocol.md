## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <tag>: { id: 13, name: "foo", color: "#01fa02" }
    <document>: { id: "...", title: "...", tagids: [ ... ], nodeids: [ ... ] } 
    <node>: { id: 1, size: 100, children: [ 2, 3, ... ], description: "..." }
    <search-result>: { id: 1, query: "...", state: "(Complete|InProgress|Error)" }
    <selection>: { tags: [ ... ], nodes: [ ... ], documents: [ ... ], searchResults: [ ... ] } (all IDs)

## API (all within /documentsets/:id])

    GET /tree/nodes
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], searchResults: [ <search-result>, ... ] }
    GET /tree/nodes/:id
    => { nodes: [ <node>, ... ] }
    POST /tree/nodes/:id?description=... (POST parameters)
    => { node: <node> }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /tags/:tag/add?tags=...&nodes=...&documents=... &searchResults=...(POST parameters)
    => { added: 4 }
    POST /tags/:tag/remove?tags=...&nodes=...&documents=...&searchResults=... (POST parameters)
    => { removed: 4 }
    POST /tags/:tag?name=name2&color=#cabfd3 (POST parameters)
    => <tag>
    POST /tags/:tag/node-counts?nodes=... (it should be GET, but the URL would be too long)
    => [ 1, 10000, 2, 2321, 3, 3124 ] (pairs of nodeid -> count)
    DELETE /tags/:tag
    => OK
    GET /tags.json
    => { tags: [ <tag with size: N>, ... ] }

    POST /searches?query=query (POST parameter)
    => OK, BadRequest or ServerError

    GET /search-results
    => [ <search-result>, <search-result>, ... ]