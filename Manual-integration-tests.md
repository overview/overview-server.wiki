## Tests

(A start. More detail is needed)

Legend:

- ☑ Has automated integration test
- ☐ Needs automated integration test
- ☢ Won't get automated integration test
- (no icon) We need to add an icon

### Registration
1. Invalid registration
    1. Bad email format
    1. Weak password
    1. Mismatched passwords
1. Valid registration
    1. New email
    1. Previously registered email

### Confirmation
1. Click on link in email
1. Paste in token in form
1. Invalid token
1. Previously confirmed token

### Login
1. ☑ Non-existing account
1. ☑ Bad password
1. Unconfirmed account
1. Unconfirmed account with bad password
1. ☑ Request password reset

### DocumentSet management
1. Import public document set
1. Import private document set
1. Import a document set treating each page as a document
1. Delete imported document set
1. Queue multiple imports
1. Delete NOT_STARTED imports
1. Delete IN_PROGRESS imports
1. Upload csv file
1. Upload csv file with url and id columns
1. Upload csv file with contents column
1. Upload csv file with snippets columns
1. Upload csv file with tags
1. Export csv file with tags in one column
1. Export csv file with tags in multiple columns
1. Share a document set with an existing user
1. Share a document set with non-existing user
1. Register as a user with whom a document set has previously been shared.
1. Stop sharing a document set with a user
1. Stop sharing a document set with a user during cloning.
1. Upload csv in IE9 and Safari
1. Restart csv upload

### DocumentSet View
1. Open Nodes
1. Select Nodes
1. View public documents
1. View private documents
1. Add tags to nodes
1. Remove tags from nodes
1. Add tags to documents
1. Remove tags from documents
1. Select tags
1. Rename tags
1. Change tag color
1. Delete tags
1. Rename Nodes
1. Select untagged
1. Tag untagged
1. Keyboard commands (j,k, arrow keys, ctrl-A)

### Mixables
1. Multiple concurrent users
    1. Importing document sets
    1. Deleting document sets
    1. Viewing document sets
1. View different document sets in multiple windows
1. View the same document set in different windows
    1. Add tags
    1. Remove tags
1. View the same list of document sets in different windows
    1. Import document sets
    1. Delete document sets

### Security
1. View other documentsets and documents via direct http calls
1. Register accounts with improper emails and weak password
1. DoS attack
1. SQL insertion in fields
1. Direct database access
1. Cross scripting 
1. Use http
1. All urls lead to login page if not logged in (except /register)

### Hosting
1. Redirects to https://www.overviewproject.org
    1. overview-project.org
    1. overview-project.com
    1. overviewproject.com
    1. www variants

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




