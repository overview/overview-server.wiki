# Useful SQL queries

## Node IDs to their child node IDs:

    SELECT node.parent_id AS id, node.id AS child_id, node.description AS child_description
    FROM node
    WHERE parent_id IN (2,91,171,799)
    ORDER BY node.id;

Notes:
* Replace `1,91,171,799` with the node IDs in the above query.
* The `ORDER BY` keeps the tree ordering consistent, but it's not strictly necessary either, if the caller is going to sort the lists by other criteria.

## Node IDs to document counts and document ID slices

    SELECT
        node_id,
        MIN(document_count) AS document_count,
        ARRAY_AGG(document_id) AS document_ids
    FROM (
        SELECT
            nd.node_id,
            COUNT(nd.document_id) OVER (PARTITION BY nd.node_id) AS document_count,
            nd.document_id,
            RANK() OVER (PARTITION BY nd.node_id ORDER BY nd.document_id) AS pos
        FROM node_document nd
        WHERE nd.node_id IN (1,2,4,5,6,10,12,17,18,19,24,30,...)
        ORDER BY nd.document_id
        ) ss
    WHERE ss.pos < 11
    GROUP BY node_id
    ORDER BY node_id

### Example output

     node_id | document_count |              document_ids               
    ---------+----------------+-----------------------------------------
           1 |           2200 | {1,2,3,4,5,6,7,8,9,10}
           2 |             48 | {19,31,91,121,159,164,172,185,191,194}
           4 |              5 | {19,487,645,1181,1570}
           5 |              2 | {645,1570}
           6 |              2 | {645,1570}
          10 |              3 | {19,487,1181}
          12 |              2 | {487,1181}
          17 |             36 | {31,91,121,159,164,172,185,191,194,285}
          18 |             36 | {31,91,121,159,164,172,185,191,194,285}
          19 |              2 | {1447,1916}
    ...

Notes:
* Replace `1,2,...` with the node IDs.
* The final `ORDER BY` is only to produce the example output below. It shouldn't be included in a programmatic query.
* This iterates over all documents in all nodes. If the root node is included in the query (which is common), that means it iterates over all documents in the document set. It also sorts all document IDs from all nodes; we may want to change this to sort by document title, which would mean another table join and a more complex sort. We can avoid all these problems by pre-computing values and storing them in the `node` table.