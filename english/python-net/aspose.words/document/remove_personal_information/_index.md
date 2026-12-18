---
title: Document.remove_personal_information property
linktitle: remove_personal_information property
articleTitle: remove_personal_information property
second_title: Aspose.Words for Python
description: "Document.remove_personal_information property. Gets or sets a flag indicating that Microsoft Word will remove all user information from comments, revisions and document properties upon saving the document."
type: docs
weight: 11100
url: /python-net/aspose.words/document/remove_personal_information/
---

## Document.remove_personal_information property

Gets or sets a flag indicating that Microsoft Word will remove all user information from comments, revisions and
document properties upon saving the document.


```python
@property
def remove_personal_information(self) -> bool:
    ...

@remove_personal_information.setter
def remove_personal_information(self, value: bool):
    ...

```

### Examples

Shows how to clear the author and company when saving a document.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
# Insert some content with personal information.
doc.built_in_document_properties.author = 'John Doe'
doc.built_in_document_properties.company = 'Placeholder Inc.'
doc.start_track_revisions(author=doc.built_in_document_properties.author, date_time=datetime.datetime.now())
builder.write('Hello world!')
doc.stop_track_revisions()
# This flag is equivalent to File -> Options -> Trust Center -> Trust Center Settings... ->
# Privacy Options -> "Remove personal information from file properties on save" in Microsoft Word.
doc.remove_personal_information = save_without_personal_info
# When enabled, saving with Aspose.Words clears the author and company properties.
# The author of a tracked revision is retained.
doc.save(file_name=ARTIFACTS_DIR + 'Document.RemovePersonalInformation.docx')
doc = aw.Document(file_name=ARTIFACTS_DIR + 'Document.RemovePersonalInformation.docx')
self.assertEqual(save_without_personal_info, doc.remove_personal_information)
self.assertEqual('John Doe', doc.revisions[0].author)
if(save_without_personal_info):
    self.assertEqual('', doc.built_in_document_properties.author)
    self.assertEqual('', doc.built_in_document_properties.company)
else:
    self.assertEqual('John Doe', doc.built_in_document_properties.author)
    self.assertEqual('Placeholder Inc.', doc.built_in_document_properties.company)
```

### See Also

* module [aspose.words](../../)
* class [Document](../)

