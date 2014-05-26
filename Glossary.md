This glossary is for developers. A computer-science degree isn't required, but it will help.

| term | meaning |
| ---- | ------- |
| document | A bunch of text (characters that can be represented in XML 1.0 _and_ XML 1.1). Every document has metadata, both for its intrinsic value and to help Overview display it. |
| document set | A bunch of documents that the user chooses to analyze together. Each document set is mostly self-contained: documents, tags, searches, trees and vizs cannot span multiple document sets. |
| file | Binary data a user uploads. A file may be used by many documents in many document sets. |
| tag | A small text string, selected by the user, that applies to a group of documents (selected by the user). |
| search | A small text string, selected by the user, that finds a group of documents (selected by their text). |
| tree | A hierarchical clustering of documents in a document set. |
| node | One entry in the tree. The root node is the top of the tree. Each node has child nodes. Through following the links you'll arrive at leaf nodes (nodes with no children). These leaf nodes point to documents. |
| viz | A way of grouping and displaying documents for the user. It's an abstract idea; the _tree_ is a concrete implementation. |