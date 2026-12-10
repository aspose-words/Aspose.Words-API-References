---
title: Document.remove_document_information method
linktitle: remove_document_information method
articleTitle: remove_document_information method
second_title: Aspose.Words for Python
description: "Document.remove_document_information method. Removes the specified kinds of information from the document."
type: docs
weight: 21301
url: /python-net/aspose.words/document/remove_document_information/
---

## remove_document_information(type) {#removedocumentinformationtype}

Removes the specified kinds of information from the document.


```python
def remove_document_information(self, type: aspose.words.RemoveDocumentInformationType):
    ...
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | [RemoveDocumentInformationType](../../removedocumentinformationtype/) | Specifies which kinds of information to remove. |

### Remarks

This method is the counterpart of the Microsoft Word "Inspect Document" feature and of the
Word VBA ``Document.RemoveDocumentInformation`` method. It removes the selected kinds of
information immediately.

When [RemoveDocumentInformationType.REMOVE_PERSONAL_INFORMATION](../../removedocumentinformationtype/#REMOVE_PERSONAL_INFORMATION) is specified,
the [Document.remove_personal_information](../remove_personal_information/) flag is set, so that the personal information stays
removed on subsequent saves of the document (as Microsoft Word does).

Not every kind of information that Word can inspect is supported by this edition; see
[RemoveDocumentInformationType](../../removedocumentinformationtype/) for the supported categories.




### Examples

Shows how to remove comments and document properties and accept tracked changes in one operation.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
builder.write("Original content. ")
comment = aw.Comment(doc=doc, author="Reviewer", initial="R", date_time=datetime.datetime(2026, 12, 1))
comment.set_text("Please review this document.")
builder.current_paragraph.append_child(comment)
doc.built_in_document_properties.author = "Author"
doc.custom_document_properties.add(name="Review status", value="Draft")
doc.track_revisions = True
doc.start_track_revisions(author="Reviewer", date_time=datetime.datetime(2026, 12, 1))
builder.writeln("Reviewed content.")
doc.stop_track_revisions()
# Combine the categories to clean up in a single call.
doc.remove_document_information(aw.RemoveDocumentInformationType.COMMENTS)
doc.remove_document_information(aw.RemoveDocumentInformationType.REVISIONS)
doc.remove_document_information(aw.RemoveDocumentInformationType.DOCUMENT_PROPERTIES)
output_path = ARTIFACTS_DIR + "Document.RemoveDocumentInformation.docx"
doc.save(file_name=output_path)
```

### See Also

* module [aspose.words](../../)
* class [Document](../)
* enum [RemoveDocumentInformationType](../../removedocumentinformationtype/)
* property [Document.remove_personal_information](../remove_personal_information/)

