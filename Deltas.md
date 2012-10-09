# Deltas

This page lists all possible deltas. See [[Transaction model]] for an explanation. They are written here in JSON-ish format for brevity.

To recap from [[Transaction model]]: a delta brings the model (either on the server or the client) from one state to another. They are transmitted in a "compressed" form, but they are applied and inverted in an "expanded" form.

## Nodes

These are deltas that can be applied to a node.

### node-edit

Renames a node.

Compressed:

    { nodeid: <Int>, description: <String> }

Expanded: (same)

Inverted: (same)

## Tags

### tag-edit

Changes a tag's name and color.

Compressed:

    { tagid: <Int>, name: <String>, color: <7-char hex String> }

Expanded: (same)

Inverted: (same)

### tag-add

Adds a tag to some documents.

This relies on a "Selection" object. Let's define it here and reuse it in the rest of the page:

    { nodeids: [<Int>], tagids: [<Int>], docids: [<Int>] }

Compressed:

    { tagid: <Int>, selection: <Selection> }

Expanded:

    { tagid: <Int>, docids: [<Int>] }

Inverted: (same)

### tag-remove

Removes a tag from some documents.

Compressed:

    { tagid: <Int>, selection: <Selection> }

Expanded:

    { tagid: <Int>, docids: [<Int>] }

Inverted: (same)

### tag-delete

Deletes a tag.

Compressed:

    { tagid: <Int> }

Expanded: (same)

Inverted:

    { tagid: <Int>, name: <String>, color: <7-char hex String> }