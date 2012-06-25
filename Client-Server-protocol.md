## JSON formats

We'll introduce some shortcuts here, rather than type out tons of JSON

    <doclist>: { docids: [...], n: 53 }
    <tag>: { id: "foo", count: 57, doclist: <doclist> }
    <taglist>: { full: [ "...", ... ], partial: [ "...", ... ] } (not <tag>s: tagids)
    <document>: { id: "...", title: "...", tagids: [...] } 
    <node>: { id: 1, doclist: <doclist>, children: [ 2, 3, ... ], taglist: <taglist>, description: "..." }
    <selection>: { tags: [ "...", ... ], nodeids: [ ... ], docids: [ ... ] }

## API (mostly within /documentsets/[id]/tree/[id])

    GET /root
    => { nodes: [ <node>, ... ], tags: [ <tag>, ... ], documents: [ <document>, ... ] }

    GET /nodes?root=ROOT&minsize=MINSIZE&depth=DEPTH
    => { nodes: [ <node>, ... ], documents: [ <document>, ... ] }

    GET /documents?tags=...,...,...&nodes=2,3,4&start=20
    => { documents: [ <document>, ... ], total_items: 55 }

    POST /tags/create?tag=...&selection=... (POST parameters)
    => { count: 3 }

    DELETE /tags/...
    => { }

