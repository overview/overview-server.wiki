# Useful SQL queries

## Node ID to list of node IDs and children at a certain depth:

    SELECT nodes.node_id, ARRAY_AGG(nodes.child_id) AS child_ids
    FROM (
        SELECT DISTINCT n6.parent_id AS node_id, n6.id AS child_id
        FROM node n1
        LEFT JOIN node n2 ON (n2.parent_id = n1.id)
        LEFT JOIN node n3 ON (n3.id = n2.id OR n3.parent_id = n2.id)
        LEFT JOIN node n4 ON (n4.id = n3.id OR n4.parent_id = n3.id)
        LEFT JOIN node n5 ON (n5.id = n4.id OR n5.parent_id = n4.id)
        LEFT JOIN node n6 ON (n6.id = n5.id OR n6.parent_id = n5.id)
        WHERE n1.id = 1
        ORDER BY n6.parent_id, n6.id) nodes
    GROUP BY nodes.node_id
    ORDER BY nodes.node_id;

### Example output

     node_id |              child_ids               
    ---------+--------------------------------------
           1 | {2,91,171,799}
           2 | {3,4,17,82,83,89,90}
           4 | {5,10}
           5 | {6}
           6 | {7}
          10 | {11,12}
    ...

Notes:
* Replace `1` with the node ID in the above query.
* The final `ORDER BY` is only to produce the example output below. It shouldn't be included in a programmatic query. (The inner `ORDER BY` keeps the tree ordering consistent, but it's not strictly necessary either, if the caller is going to sort the lists by other criteria.)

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