   

    GET /filegroups
    => { filegroups: [ { guid: <guid> name: <name> state: <state> }, ... ] }   

    POST /filegroups?guid=<guid>&name=<name>    # POST params
    => Ok, BadRequest if guid exists

    GET /filegroups/:guid/files
    => { files: [ { guid: <guid> name: <name> state: <state> }, ... ]} # what else? size, uploaded_at?

    PUT /filegroups/:filegroupGuid/files/:fileGuid?name=<name>&size=<size>&lastModified=<date>  # PUT params. Do we need lastModified?
    => OK, NotFound if fileGroupGuid does not exist, BadRequest fileGuid exists

    HEAD /filegroups/:filegroupGuid/files/:fileGuid  
    => Content-range header shows how much has been uploaded. Ok, NotFound if fileGroupGuid or fileGuid do not exist

    PATCH /filegroups/:filegroupGuid/files/:fileGuid
    => Ok when complete, NotFound if filegroupGuid or fileGuid don't exist. BadRequest if given content-range would create a gap

    POST /filegroups/:guid/finish?lang=<lang>&stopwords=<stopwords>&ocr=<bool> 
    => Ok, NotFound if guid does not exist
    



    state => 1, 2, 3 # Complete, InProgress, Error