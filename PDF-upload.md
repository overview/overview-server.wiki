# Requirements:

* Users must be able to upload PDF files.
* Overview must extract the text from the PDF files and cluster by it.
* Users must be able to resume uploads, in case the upload is interrupted.
* Overview must support huge uploads.

# UI Mock-up:

We can do something similar to GMail:

```
PDF files to upload:

* [Add new files, or drag-and-drop here]
* [remove all]
* file1.pdf (2MB, modified 2013-08-05) [remove]
* file2.pdf (20MB, modified 2013-08-05) [++++++-------------] [remove]
* file3.pdf (30MB, modified 2013-08-05) (upload failed: re-add this file or remove it) [remove]

Options:

* [ ] make each page its own document
* Language: [English]
* Words to ignore: [foo bar]

[Submit]
(You may submit before the uploads are finished)
```

# JavaScript implementation

See [[MassUpload]]. This may be spun into its own project.

# Back-end implementation

See [[PdfUpload Design]]  
And [[PdfUpload Client Server Protocol]]