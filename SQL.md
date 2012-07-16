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

## Node IDs to document counts

    SELECT node_document.node_id, COUNT(*) AS document_count
    FROM node_document
    WHERE node_id IN (1,2,4,5,6,10,12,17,18,19,24,30...)
    GROUP BY node_document.node_id
    ORDER BY node_document.node_id;

### Example output

     node_id | document_count 
    ---------+----------------
           1 |           2200
           2 |             48
           4 |              5
           5 |              2
           6 |              2
          10 |              3
          12 |              2
          17 |             36
    ...

Notes:
* Replace `1,2,...` with the node IDs.
* The final `ORDER BY` is only to produce the example output below. It shouldn't be included in a programmatic query.