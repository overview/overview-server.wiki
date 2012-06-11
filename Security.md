We know we need:
* login and session best practices (see http://stackoverflow.com/questions/549/the-definitive-guide-to-forms-based-website-authentication)
* ACL on documents
* validation on all user inputs
* validation on document inputs / escapes on document output
* XSS attacks from document viewer and other embedded pages
* Documented threat model
* Terms of Service
* Privacy policy

May also need...
* HTTPS transport
* encrypted storage for documents/tags?
* separation of user information DB and document DB
* policy for dealing with law enforcement/DMCA
* protection from illegal uploads
* mitigate risk from rogue insider
* separate processing for each user to prevent server overloading