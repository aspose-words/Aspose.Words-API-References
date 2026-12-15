---
title: Document.removeDocumentInformation method
linktitle: removeDocumentInformation method
articleTitle: removeDocumentInformation method
second_title: Aspose.Words for Node.js
description: "Document.removeDocumentInformation method. Removes the specified kinds of information from the document."
type: docs
weight: 690
url: /nodejs-net/aspose.words/document/removeDocumentInformation/
---

## removeDocumentInformation(type) {#removedocumentinformationtype}

Removes the specified kinds of information from the document.


```js
removeDocumentInformation(type: Aspose.Words.RemoveDocumentInformationType)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | [RemoveDocumentInformationType](../../removedocumentinformationtype/) | Specifies which kinds of information to remove. |

### Remarks

This method is the counterpart of the Microsoft Word "Inspect Document" feature and of the
Word VBA ``Document.RemoveDocumentInformation`` method. It removes the selected kinds of
information immediately.

When [RemoveDocumentInformationType.RemovePersonalInformation](../../removedocumentinformationtype/#RemovePersonalInformation) is specified,
the [Document.removePersonalInformation](../removePersonalInformation/) flag is set, so that the personal information stays
removed on subsequent saves of the document (as Microsoft Word does).

Not every kind of information that Word can inspect is supported by this edition; see
[RemoveDocumentInformationType](../../removedocumentinformationtype/) for the supported categories.




### See Also

* module [Aspose.Words](../../)
* class [Document](../)
* enum [RemoveDocumentInformationType](../../removedocumentinformationtype/)
* property [Document.removePersonalInformation](../removePersonalInformation/)

