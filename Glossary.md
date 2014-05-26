This glossary is for developers.

| term | meaning |
| ---- | ------- |
| document | A bunch of text (characters that can be represented in XML 1.0 _and_ XML 1.1). Every document has metadata, both for its intrinsic value and to help Overview display it. |
| document set | A bunch of documents that the user chooses to analyze together. Each document set is mostly self-contained: documents, tags, searches, trees and vizs cannot span multiple document sets. |
| file | A file a user uploads. (A document may refer to a file.) A file may be used by many documents in many document sets. |
| tag | A small text string, selected by the user, that applies to a group of documents (selected by the user). |
| search | A small text string, selected by the user, that finds a group of documents (selected by their text). |
| tree | A hierarchical clustering of documents in a document set. |
| node | One entry in the tree. A node is either a leaf (and contains only documents) or contains child nodes (which contain all its documents). The root node contains all documents; the sum of all leaf nodes contains all documents. |
| viz | A way of grouping and displaying documents for the user. (The _tree_ is a viz.) |