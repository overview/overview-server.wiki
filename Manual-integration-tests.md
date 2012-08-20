## Tests

(A start. More detail is needed)

### Main flow
1. Login 
1. Try different queries: Giraffe, Gorilla, Cousin (~800 docs), Sister (~2,000 docs).
    1. There should be progress indication
    1. Document sets should not be viewable before processing is complete
1. Select a document set to view
    1. Expand Nodes
    1. Zoom in and out
    1. Select a document, it should appear in the document view
1. Add tags
    1. Select some nodes
    1. Add tags
    1. Select a subset of tagged documents and remove tags
    1. Reload document set and verify that documents are still tagged
1. Delete the document set
1. Logout

### Authentication
1. Try to access URLs without logging in.
    1. Result should be redirect to login page
1. Login and try to access document sets and documents of other users


### Stress test




