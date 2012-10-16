# Transaction model

To support undo and concurrent editing, we update our model following a set of "transactions".

## Definitions

The **server** is our cluster of web servers. They communicate with a **database**, another cluster.

The **model** is all the data in a single document set. It is too _big_ to be copied between the database and the server, so only the _database_ can see the **complete model**. But the server, being a crafty proxy, can query for any parts of the complete model that it needs, whenever it wants, so as far as the client is concerned, the **server model** is complete. The **client model** is at the lower end of the food chain.

We alter the model (client, server or complete) via a **transaction** (**client transaction**, **server transaction** and **database transaction**). Conceptually, transactions are applied to models one-at-a-time, that is, in serial. So each transaction brings a model from one **version** to the next. A version is a snapshot of the complete model; for each complete version, each client will hold a **client version**, which is a subset of the complete version.

As users edit the model, client versions will diverge from server versions. On the client, we have the concept of a **trunk** version, which is what the client version would look like if no edits were ever made by the user, and a **divergent version**, which is what the user wants the trunk version to become.

Transactions behave differently in the client, server and database. They all share the concept of a **delta**, which contains all the information we need to transition the model from one version to another.

A delta can be too large for the client to transmit to the server and too large for the server to transmit to the database. (Tagging 5 million documents, each with an 8-byte ID, will consume 40MB.) So we introduce the notion of a **compressed delta**, which is quick to transmit (i.e., "add tag 3 to node 7"), and a **expanded delta**, which represents "what changed"--akin to a diff.

A compressed delta can only be expanded when it is combined with a version.

An expanded delta can be **inverted**, which gives "undo" behavior. A compressed delta cannot be inverted (because it would depend upon the version it means to revert to).

Because an expanded delta is invertible, it sometimes holds information about the previous state. For instance, an expanding delta representing "rename tag 'foo' to 'bar'" will need to contain both 'bar' (to apply it forwards) and 'foo' (to apply it backwards). It also can't claim to make changes it can't make. For instance, "tag these 15 documents with tag 'foo'", when expanded, won't contain any documents that already have the tag 'foo'.

We can also categorize deltas as **client delta**, **server delta** and **database delta**. (Server deltas are always compressed; client and database deltas can be both, but they cannot be transmitted when expanded.)

There will be lots of deltas flying around in the rest of this page, as tricky chains of events play out. Remember that each delta can be traced back to one action on a client.

## The challenge

(This is the "why". Skip this section to arrive at the "how".)

We want a collaborative workspace with undo. That means:

* (_Multiple clients_) Many users, all editing at once
* (_Divergent clients_) As users make changes, applying deltas to their client versions, their versions will not be the same as the complete version or each other's client versions.
* (_Eventual consistency_) If every user takes a deep breath (or two) and waits for all transactions to complete, every client version will again be a subset of the server version.
* (_Serialized versions_) If two users send a delta at the exact same time, the server will pick one to run first.
* (_Atomicity_) There is no intermediate state between versions.
* (_Asynchronous transactions_) Any delta must apply successfully to any version of the model. (Otherwise we'd create user-interface hell when serializing versions.) If a delta makes no sense when applied to a version, it should silently become a no-op.
* (_Undo_) If every database delta is undone in order, the model will return to its initial version.

We can combine these requirements to make more design decisions explicit:

* (_Invertible deltas_) Any expanded delta must have an inverse.
* (_Non-commutative_) Sometimes, reordering deltas (as we must do, for serialized versions) produces different results. That's okay.
* (_Write-only transactions_) Since deltas travel from a single user to the server, and from the server to all users, there is no need for the server to fetch data from the database in a transaction ("transaction" in our lingo--not in the SQL sense). The client can write and forget, and the server can write and forget.

It's not too hard to expand this into broad error-handling policy, too:

* (_No logical errors_) Because transactions are write-only, the database cannot throw errors.
* (_No user errors_) Because the database cannot throw errors, the user cannot *cause* errors. Everything the user does is accepted. (The client may provide interaction before creating a delta--such as an "are you sure?"--and the server may throw an error if a buggy client generates a syntactically incorrect delta.)
* (_Programmer errors_) If a delta fails to apply correctly in its entirety, it will not be applied at all.
* (_Connection errors_) If the client fails to communicate to the server, the server fails to communicate to the database, or the server fails to broadcast to clients, the affected transactions will stall.

If the client can't connect to the server, the user will be notified; if the server can't connect to the database, the user can be notified, as well. If the server can't broadcast to clients, the client can detect the issue (by polling, for instance) and notify the user.

## Transactions on client, server and database

A transaction involves a delta. For details on what data these deltas contain, see [[Deltas]].

### Client transactions

The client maintains a **trunk** version and an **outbox**. Combined, they create a **divergent version**. It also maintains a client-side **delta archive**, which comes in handy for undo operations.

When the user makes a change, the client:

1. Creates a delta, creating and attaching a GUID (which must be globally unique)
2. Expands the delta
3. Applies the expanded delta to its divergent version
4. Adds the expanded delta to the outbox
5. Sends the compressed delta to the server

When the server broadcasts a delta to the client, it will contain a version number and the GUID. The client:

1. (optimization) Compares the delta's GUID with the oldest GUID in the outbox. Removes the item from the outbox and returns, if they are equal.
2. Inverts all expanded deltas in the outbox and applies them all to the divergent version (returning the divergent version to trunk, temporarily)
3. Expands the delta from the server
4. Applies the expanded delta to its divergent version (trunk), updating trunk
5. Adds the expanded delta and its GUID to the delta archive
6. Updates the trunk version number to the one the server sent (incrementing it by one)
7. For each delta in the outbox, re-expands the delta (re-storing it in the outbox) and re-applies it

The client can tell when the server is not up to speed with the latest changes, by checking the length of the outbox.

This loop can be run on a batch of deltas at a time, for an enormous speedup. Remember to apply step 1 to every incoming delta.

### Server transactions

When the client submits a compressed delta (or list of compressed deltas), the server:

1. Checks that the user has access to the given document set
2. Validates the delta for syntax and semantics (not checking anything on the database)
3. Transcribes the compressed delta to a compressed delta in a format the database understands (e.g., an SQL instruction)
4. Submits the delta to the database
5. Returns "Ok"

### Database transactions

When the server submits a compressed delta to the database, the database:

1. Expands the delta
2. Applies the expanded delta to the complete version
3. Increments the **complete version number** (a natural number starting at 0)
4. Stores the compressed delta, the expanded delta, the client's GUID and the complete version number in the **delta archive**

## Broadcasts

After a database transaction is complete, the server must broadcast the result to clients. For now, we do this by polling:

1. The client polls the server for changes, sending its trunk version number
2. The server queries the database for all compressed deltas with a higher version number, in order
3. The database responds with an ordered list of (version number, client GUID, compressed delta)
4. The server returns the list to the client
5. The client handles each delta

## Undo

For undo, the client needs a bit more machinery:

* An **undo list**, a list which only stores the user's own deltas. (This mimics the outbox more than it does the delta archive.)
* An **undo list pointer**, which helps us manage "redo" as well.

When the client performs a transaction, it:

1. Truncates the undo list, removing everything after the undo list pointer
2. Appends the expanded delta and its GUID to the undo list
3. Increments the undo list pointer

When the user hits "undo", the client:

1. Creates a compressed delta for the "undo" action, which consists of the GUID of the delta the undo list pointer points to
2. Decrements the undo pointer
3. Follows the steps in "client transactions"

When the user hits "redo", the client:

1. Returns, if the undo list pointer points to the end of the list
2. Increments the undo pointer
3. Creates a compressed delta for the "redo" action, which consists of the GUID of the delta the undo list pointer points to
4. Follows the steps in "client transactions"

Aside from this, "undo" and "redo" transactions are identical to any other. The compressed delta consists solely of a GUID, and both the client and the server can expand it, based on their delta archives.

## Visibility and Scope

This section answers the question: what does the client do when it doesn't have enough information to fully apply a compressed delta from the server?

### Scope

More fundamentally, how do we know when client _does_ have enough information to fully apply a delta?

Each compressed delta in the database has a **scope**, which consists of **guids**, **documents** and **nodes**. These refer to all the objects that must be read to expand the delta or must be written to while applying the delta.

Within a delta, here's the meaning of each:

* **guids**: a list of GUIDs the delta requires. For instance, a client can only apply an "undo" delta if it has the original delta in its delta archive.
* **documents**: a list of (IDs of) documents changed. This will be non-empty when tagging or renaming documents. It will not appear when the compressed delta has no documents--for example, when tagging a node.
* **nodes**: a list of nodes changed. This _will_ appear when tagging documents (or tags), because tagging documents (or tags) changes nodes' tag counts. Each node is specified as an ordered list of IDs, from the deepest ID to the root. (Other clients may not have each node loaded, which is why we need lists.)
* **tags**: a list of tags whose doclists have changed. (doclists are the only portions of tags which may change without the client being aware.)

Only the database can calculate the **complete scope** of a delta, because nodes' parents can change. The client calculates its own **incomplete scope** when expanding deltas.

Each time the client applies a delta, there is an implicit scope:

* When the user changes something, the client calculates the incomplete scope as it expands the delta.
* When the user hits "undo", the client uses the incomplete scope from its delta archive.
* When the server broadcasts a change, the client uses the complete scope provided by the server. (It also replaces its own incomplete scope, as this can help with later operations.)

A delta is out-of-scope on a client when any of the following applies to its scope:

* The client does not have one of the needed guids in its delta archive.
* The delta contains a node or document the client has not loaded **and** the delta cannot be applied without it.

As that last point implies, there is some per-delta logic here. For example:

* When renaming a document, it does not matter whether the document or its nodes are loaded.
* When tagging a single document using a delta with a complete scope, it does not matter which nodes or tags are loaded: given a complete scope, the client has all the information it needs to adjust nodes' tag counts and tags' counts. (Remember, the complete scope would not contain any documents, tags or nodes if nothing were tagged, regardless of the contents of the delta.)
* When tagging multiple documents, it sometimes does matter which nodes are loaded.
* When tagging a single document using a delta with an incomplete scope, it does matter which nodes are loaded: if nodes are loaded below the incomplete scope's leaf node, their counts must be updated.

When the user expands or contracts a node on the client, it adjusts what is **visible** to the user. When {new visible portion} ⊄ {old visible portion}, the client must recalculate all incomplete scopes. (On the client, {deltas with incomplete scopes} ⊆ {deltas in outbox}.)

Clients must apply out-of-scope deltas. (As a degenerate catch-all, applying an out-of-scope delta can be a no-op.) Then they must queue a **refresh** of the visible portions of their divergent version which intersect with any delta's scope.

### Refresh

The **out-of-date portion** of a divergent version (or trunk) is intersection of the visible portion of the divergent version with the union of all delta scopes.

Intuitively, it is the set of all documents and nodes that are visible on the client which are potentially stale. As intuition suggests, it may be a superset but it may not be a strict subset; practically, we want to keep this set as small as possible.

The out-of-date portion on the client only grows when more out-of-scope deltas are found; it never shrinks. It is undesirable for the client to have any out-of-date portion, since the user is not seeing accurate information.

To resolve this issue, the client must request a **refresh**. A refresh is an _expanded_ description of the out-of-date portion. For instance, in the degenerate case (a missing guid) the out-of-date portion is encoded as all document IDs, tag IDs and node IDs.

The server can only respond to a refresh with the current version of the model, since only the current version is available to it. Therefore, its response will contain the version number along with descriptions of all requested documents, tags and nodes.

(Given 5,000 loaded documents in 1,000 loaded nodes--a practical maximum--requests will roughly have a maximum uncompressed size of 60kb and responses will be perhaps 15MB. These ought to compress well, to ~20kb and 6MB.)

When the client receives a refresh response, it will:

1. Compare the version in the response with its own version of trunk. If the client trunk version is behind the response's version, it will apply deltas from the server until the versions match. (This will potentially add to the out-of-scope portion.)
2. Compare the version in the response with its own version of trunk. If the client trunk version is ahead of the response's version, it will rewind using the delta archive. (This will potentially add to the out-of-scope portion.)
3. Rewind the outbox. (This will potentially add to the out-of-scope portion.)
3. Replace all nodes, tags and documents with the data specified in the response.
4. Remove all nodes, tags and documents in the response from its out-of-scope portion.
5. Fast-forward the outbox. (This will re-expand and re-apply deltas, potentially adding to the out-of-scope portion.)
6. Check if the out-of-scope portion is not empty. If it is not empty, queue another refresh.

It would make sense for implementations to combine refreshes with polls. Not only would this entail fewer server requests; it would also remove 2 and 5 from the above list, which would reduce the size and likelihood of a subsequent refresh.