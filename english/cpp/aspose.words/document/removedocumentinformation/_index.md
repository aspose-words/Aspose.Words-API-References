---
title: Aspose::Words::Document::RemoveDocumentInformation method
linktitle: RemoveDocumentInformation
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Document::RemoveDocumentInformation method. Removes the specified kinds of information from the document in C++.'
type: docs
weight: 67875
url: /cpp/aspose.words/document/removedocumentinformation/
---
## Document::RemoveDocumentInformation method


Removes the specified kinds of information from the document.

```cpp
void Aspose::Words::Document::RemoveDocumentInformation(Aspose::Words::RemoveDocumentInformationType type)
```


| Parameter | Type | Description |
| --- | --- | --- |
| type | Aspose::Words::RemoveDocumentInformationType | Specifies which kinds of information to remove. |
## Remarks


This method is the counterpart of the Microsoft Word "Inspect Document" feature and of the Word VBA **Document.RemoveDocumentInformation** method. It removes the selected kinds of information immediately.

When [RemovePersonalInformation](../../removedocumentinformationtype/) is specified, the [RemovePersonalInformation](../get_removepersonalinformation/) flag is set, so that the personal information stays removed on subsequent saves of the document (as Microsoft Word does).

Not every kind of information that Word can inspect is supported by this edition; see [RemoveDocumentInformationType](../../removedocumentinformationtype/) for the supported categories.
## Examples


Shows how to remove comments and document properties and accept tracked changes in one operation.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);
builder->Write(u"Original content. ");

auto comment = System::MakeObject<Aspose::Words::Comment>(doc, u"Reviewer", u"R", System::DateTime(2026, 12, 1));
comment->SetText(u"Please review this document.");
builder->get_CurrentParagraph()->AppendChild<System::SharedPtr<Aspose::Words::Comment>>(comment);

doc->get_BuiltInDocumentProperties()->set_Author(u"Author");
doc->get_CustomDocumentProperties()->Add(u"Review status", System::String(u"Draft"));

doc->set_TrackRevisions(true);
doc->StartTrackRevisions(u"Reviewer", System::DateTime(2026, 12, 1));
builder->Writeln(u"Reviewed content.");
doc->StopTrackRevisions();

// Combine the categories to clean up in a single call.
doc->RemoveDocumentInformation(RemoveDocumentInformationType::Comments | RemoveDocumentInformationType::Revisions | RemoveDocumentInformationType::DocumentProperties);

System::String outputPath = get_ArtifactsDir() + u"Document.RemoveDocumentInformation.docx";
doc->Save(outputPath);
```
## See Also

* [RemoveDocumentInformationType](../../removedocumentinformationtype/)
* [RemovePersonalInformation](../get_removepersonalinformation/)

* Enum [RemoveDocumentInformationType](../../removedocumentinformationtype/)
* Class [Document](../)
* Namespace [Aspose::Words](../../)
* Library [Aspose.Words for C++](../../../)
