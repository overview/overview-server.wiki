   
    GET /files
    => { files: [ { guid: <guid> name: <name> lastModifiedDate: <string> size: <integer> uploadedSize: <integer> }, ... ]}
    - If there's no filegroup, return {}

    PUT /files/:fileGuid?lastModifiedDate=<ISO 8601 date>
    => OK, BadRequest fileGuid exists
    - if there's no filegroup, create one
    - name is in content-disposition and size is in content-length header

    HEAD /files/:fileGuid
    => Content-range header shows how much has been uploaded. Ok, NotFound if fileGuid does not exist
    - if there's no filegroup, return a 404

    PATCH /files/:fileGuid
    => Ok when complete, NotFound if fileGuid doesn't exist. BadRequest if given content-range would create a gap
    - if no filegroup, return a 404

    POST /files/options?name=<name>&lang=<lang>&stopwords=<stopwords>&ocr=<bool> 
    - if there's no filegroup, create one

    POST /files/finish
    - if there's no filegroup or no options, return a 400

    POST /files/cancel
    - if there's no filegroup, return a 400
