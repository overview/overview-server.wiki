**ONA Release**

overviewproject.org has a welcoming main page which asks for a login, or allows the creation of a new login. Once logged in, the user sees their document sets, with a button to create. 

DocumentSet creation page displays a DocumentCloud search field and results, allowing the user to refine their query using the DC search syntax. It also allows the user to log in to DC, if they have a login, and once logged in lists the user's projects. Users can either choose the result of a DC search or a DC project to create a docset. A name must be provided to create a document set.

When the user clicks create, they return to the document set list page with a message saying "pending..." The new document set is listed with an icon showing that it is loading. When the load completes, the icon goes away and it can be clicked.
 
Choosing a docset from the docset list page goes to tree view. Tree view has tree, tag UI, document list, and document viewer. Tree has pan, zoom, expand/collapse nodes.

All pages (incl tree view) have a consistent visual style, with home,  help, logout buttons, plus username display. The help screen gives basic instructions incl a video tutorial and links to further reading, plus contact information and a support request form which sends an email to the team.

All docsets are private to each user, and accessible via fixed URL. ??should we make public instead? or allow private/public switch?
 

**Classic Use Case**

A user obtains a large set of documents, all at once, from FOIA, a leak, a download, a web scrape, on paper, etc. They prepare the documents as needed, including possibly scanning them from paper, splitting large PDFs into individual docs, etc. so that the result is one document per file. They upload these files in bulk to DocumentCloud (although there is no bulk upload tool yet!) and mark them all as belonging to a specific project. 

The document set does not change rapidly or at all, because it originates as an essentially static set of files, e.g. every email during a particular period as obtained via FOIA. Each document is perhaps one page to a few dozen pages long. They are mostly not numerical, graphical, or structured data, e.g. spreadsheets, tables. There may be many different types and formats of documents. There are at least a few hundred documents, up to millions.

Then they bring this project into Overview. Eventually DC may add a button to do this, but for the moment
let's say the user logs into Overview and enters either the DC URL for the project or the DC project ID. Overview imports all of these documents, or rather, the text. This is done in a separate worker process and may take a while. The user's document set list shows the processing status and updates automatically (without page refresh) when done. 

Once the document set is processed, the user can explore it using visualizations which are basically the same as the ones in the prototype. Created tags are stored along with the document set. A tag can be turned into a list of document URLs that the user can export into other applications, if desired. The user can also set the document set to public so anyone can explore (but not necessarily alter) the document visualization and tag set. The main analysis process, where the user explores and generates a tag set, probably takes a few hours to a few weeks.


  