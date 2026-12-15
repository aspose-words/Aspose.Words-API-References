---
title: RemoveDocumentInformationType enumeration
linktitle: RemoveDocumentInformationType enumeration
articleTitle: RemoveDocumentInformationType enumeration
second_title: Aspose.Words for Node.js
description: "Aspose.Words.RemoveDocumentInformationType enumeration. Specifies the kinds of information that can be removed from a document by [Document.removeDocumentInformation()](../document/removeDocumentInformation/#removedocumentinformationtype)."
type: docs
weight: 1120
url: /nodejs-net/aspose.words/removedocumentinformationtype/
---

## RemoveDocumentInformationType enumeration

Specifies the kinds of information that can be removed from a document by
[Document.removeDocumentInformation()](../document/removeDocumentInformation/#removedocumentinformationtype).


This enumeration mirrors a subset of the Word VBA ``WdRemoveDocInfoType`` enumeration that
corresponds to the "Inspect Document" feature of Microsoft Word.

More than one value can be combined with the bitwise OR operator, for example
``RemoveDocumentInformationType.Comments | RemoveDocumentInformationType.Revisions``.




### Members

| Name | Description |
| --- | --- |
| None | Specifies that no information should be removed. |
| Comments | Removes all comments, including their replies, from the document. |
| Revisions | Accepts all tracked revisions and turns off revision tracking (as Microsoft Word does). |
| DocumentProperties | Removes all custom document properties and clears the personal built-in document properties (author, company, manager, keywords, title, comments, category, content status, hyperlink base, last saved by) as well as the last printed time. |
| RemovePersonalInformation | Removes personal information (author, company, manager, last saved by and the e-mail related custom document properties) and sets the [Document.removePersonalInformation](../document/removePersonalInformation/) flag, so that the information stays removed on subsequent saves. The title and the save/create times are left intact. |
| CustomXmlData | Removes all custom XML data parts from the document. |
| HeadersFootersAndWatermarks | Removes all headers and footers from every section of the document. This also removes watermarks, because watermarks are stored inside headers and footers. |
| HiddenText | Removes all runs that are formatted as hidden text (as Microsoft Word does). Hidden paragraph marks are made visible instead of being removed. |
| HiddenShapes | Removes all hidden shapes and group shapes from the document. |
| All | Removes all supported kinds of information from the document. |

### See Also

* module [Aspose.Words](../)

