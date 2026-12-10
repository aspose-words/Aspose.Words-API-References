---
title: RemoveDocumentInformationType enumeration
linktitle: RemoveDocumentInformationType enumeration
articleTitle: RemoveDocumentInformationType enumeration
second_title: Aspose.Words for Python
description: "aspose.words.RemoveDocumentInformationType enumeration. Specifies the kinds of information that can be removed from a document by [Document.remove_document_information()](../document/remove_document_information/#removedocumentinformationtype)."
type: docs
weight: 20801
url: /python-net/aspose.words/removedocumentinformationtype/
---

## RemoveDocumentInformationType enumeration

Specifies the kinds of information that can be removed from a document by
[Document.remove_document_information()](../document/remove_document_information/#removedocumentinformationtype).


This enumeration mirrors a subset of the Word VBA ``WdRemoveDocInfoType`` enumeration that
corresponds to the "Inspect Document" feature of Microsoft Word.

More than one value can be combined with the bitwise OR operator, for example
``RemoveDocumentInformationType.Comments | RemoveDocumentInformationType.Revisions``.




### Members

| Name | Description |
| --- | --- |
| NONE | Specifies that no information should be removed. |
| COMMENTS | Removes all comments, including their replies, from the document. |
| REVISIONS | Accepts all tracked revisions and turns off revision tracking (as Microsoft Word does). |
| DOCUMENT_PROPERTIES | Removes all custom document properties and clears the personal built-in document properties (author, company, manager, keywords, title, comments, category, content status, hyperlink base, last saved by) as well as the last printed time. |
| REMOVE_PERSONAL_INFORMATION | Removes personal information (author, company, manager, last saved by and the e-mail related custom document properties) and sets the [Document.remove_personal_information](../document/remove_personal_information/) flag, so that the information stays removed on subsequent saves. The title and the save/create times are left intact. |
| CUSTOM_XML_DATA | Removes all custom XML data parts from the document. |
| HEADERS_FOOTERS_AND_WATERMARKS | Removes all headers and footers from every section of the document. This also removes watermarks, because watermarks are stored inside headers and footers. |
| HIDDEN_TEXT | Removes all runs that are formatted as hidden text (as Microsoft Word does). Hidden paragraph marks are made visible instead of being removed. |
| HIDDEN_SHAPES | Removes all hidden shapes and group shapes from the document. |
| ALL | Removes all supported kinds of information from the document. |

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

Shows how to remove hidden text and shapes while keeping visible content.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
builder.writeln("Visible text.")
builder.font.hidden = True
builder.writeln("Hidden text.")
builder.font.hidden = False
visible_shape = builder.insert_shape(shape_type=aw.drawing.ShapeType.RECTANGLE, width=100, height=50)
hidden_shape = builder.insert_shape(shape_type=aw.drawing.ShapeType.RECTANGLE, width=100, height=50)
hidden_shape.hidden = True
doc.remove_document_information(aw.RemoveDocumentInformationType.HIDDEN_TEXT)
doc.remove_document_information(aw.RemoveDocumentInformationType.HIDDEN_SHAPES)
```

Shows how to remove custom XML parts, headers, footers, and watermarks from a document.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
builder.writeln("Document body.")
builder.move_to_header_footer(aw.HeaderFooterType.HEADER_PRIMARY)
builder.write("Draft header.")
builder.move_to_header_footer(aw.HeaderFooterType.FOOTER_PRIMARY)
builder.write("Draft footer.")
doc.watermark.set_text(text="Draft")
doc.custom_xml_parts.add(id='{' + str(uuid.uuid4()) + '}', xml="<review><status>Draft</status></review>")
doc.remove_document_information(aw.RemoveDocumentInformationType.CUSTOM_XML_DATA)
doc.remove_document_information(aw.RemoveDocumentInformationType.HEADERS_FOOTERS_AND_WATERMARKS)
```

Shows how to clear personal information from a document while retaining its title.

```python
doc = aw.Document()
doc.built_in_document_properties.author = "Jane Doe"
doc.built_in_document_properties.company = "Contoso"
doc.built_in_document_properties.title = "Quarterly report"
# Removing personal information also sets the document's privacy flag for subsequent saves.
doc.remove_document_information(aw.RemoveDocumentInformationType.REMOVE_PERSONAL_INFORMATION)
```

Shows how to keep all information or remove all supported categories from a document.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
builder.writeln("Visible content.")
builder.font.hidden = True
builder.writeln("Hidden content.")
doc.custom_document_properties.add(name="Review status", value="Draft")
unchanged = doc.clone()
unchanged.remove_document_information(aw.RemoveDocumentInformationType.NONE)
doc.remove_document_information(aw.RemoveDocumentInformationType.ALL)
```

### See Also

* module [aspose.words](../)

