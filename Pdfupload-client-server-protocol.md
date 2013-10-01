   
    GET /files
    => { files: [ { guid: <guid> name: <name> lastModifiedDate: <string> size: <integer> uploadedSize: <integer> }, ... ]}
    - If there's no filegroup, return {}

    PUT /files/:fileGuid?name=<name>&size=<size>&lastModified=<date>  # PUT params. Do we need lastModified?
    => OK, NotFound if fileGroupGuid does not exist, BadRequest fileGuid exists
    - if there's no filegroup, create one

    HEAD /files/:fileGuid
    => Content-range header shows how much has been uploaded. Ok, NotFound if fileGroupGuid or fileGuid do not exist
    - if there's no filegroup, return a 404

    PATCH /files/:fileGuid
    => Ok when complete, NotFound if filegroupGuid or fileGuid don't exist. BadRequest if given content-range would create a gap
    - if no filegroup, return a 404

    POST /files/options?lang=<lang>&stopwords=<stopwords>&ocr=<bool> 
    - if there's no filegroup, create one

    POST /files/finish
    => Ok, NotFound if guid does not exist
    - if there's no filegroup or no options, return a 400

    state => 1, 2, 3 # Complete, InProgress, Error