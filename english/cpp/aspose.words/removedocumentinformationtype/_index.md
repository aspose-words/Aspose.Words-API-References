---
title: Aspose::Words::RemoveDocumentInformationType enum
linktitle: RemoveDocumentInformationType
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::RemoveDocumentInformationType enum. Specifies the kinds of information that can be removed from a document by RemoveDocumentInformation() in C++.'
type: docs
weight: 112000
url: /cpp/aspose.words/removedocumentinformationtype/
---
## RemoveDocumentInformationType enum


Specifies the kinds of information that can be removed from a document by [RemoveDocumentInformation()](../document/removedocumentinformation/).

```cpp
enum class RemoveDocumentInformationType : int
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| All | 255 | Removes all supported kinds of information from the document. |
| Comments | 1 | Removes all comments, including their replies, from the document. |
| CustomXmlData | 16 | Removes all custom XML data parts from the document. |
| DocumentProperties | 4 | Removes all custom document properties and clears the personal built-in document properties (author, company, manager, keywords, title, comments, category, content status, hyperlink base, last saved by) as well as the last printed time. |
| HeadersFootersAndWatermarks | 32 | Removes all headers and footers from every section of the document. This also removes watermarks, because watermarks are stored inside headers and footers. |
| HiddenShapes | 128 | Removes all hidden shapes and group shapes from the document. |
| HiddenText | 64 | Removes all runs that are formatted as hidden text (as Microsoft Word does). Hidden paragraph marks are made visible instead of being removed. |
| None | 0 | Specifies that no information should be removed. |
| RemovePersonalInformation | 8 | Removes personal information (author, company, manager, last saved by and the e-mail related custom document properties) and sets the [RemovePersonalInformation](../document/get_removepersonalinformation/) flag, so that the information stays removed on subsequent saves. The title and the save/create times are left intact. |
| Revisions | 2 | Accepts all tracked revisions and turns off revision tracking (as Microsoft Word does). |

## Remarks


This enumeration mirrors a subset of the Word VBA **WdRemoveDocInfoType** enumeration that corresponds to the "Inspect Document" feature of Microsoft Word.

More than one value can be combined with the bitwise OR operator, for example **RemoveDocumentInformationType.Comments | RemoveDocumentInformationType.Revisions**.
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

Shows how to remove hidden text and shapes while keeping visible content.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);
builder->Writeln(u"Visible text.");
builder->get_Font()->set_Hidden(true);
builder->Writeln(u"Hidden text.");
builder->get_Font()->set_Hidden(false);

System::SharedPtr<Aspose::Words::Drawing::Shape> visibleShape = builder->InsertShape(ShapeType::Rectangle, static_cast<double>(100), static_cast<double>(50));
System::SharedPtr<Aspose::Words::Drawing::Shape> hiddenShape = builder->InsertShape(ShapeType::Rectangle, static_cast<double>(100), static_cast<double>(50));
hiddenShape->set_Hidden(true);

doc->RemoveDocumentInformation(RemoveDocumentInformationType::HiddenText | RemoveDocumentInformationType::HiddenShapes);
```

Shows how to remove custom XML parts, headers, footers, and watermarks from a document.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);
builder->Writeln(u"Document body.");
builder->MoveToHeaderFooter(HeaderFooterType::HeaderPrimary);
builder->Write(u"Draft header.");
builder->MoveToHeaderFooter(HeaderFooterType::FooterPrimary);
builder->Write(u"Draft footer.");
doc->get_Watermark()->SetText(u"Draft");
doc->get_CustomXmlParts()->Add(System::Guid::NewGuid().ToString(u"B"), u"<review><status>Draft</status></review>");

doc->RemoveDocumentInformation(RemoveDocumentInformationType::CustomXmlData | RemoveDocumentInformationType::HeadersFootersAndWatermarks);
```

Shows how to clear personal information from a document while retaining its title.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
doc->get_BuiltInDocumentProperties()->set_Author(u"Jane Doe");
doc->get_BuiltInDocumentProperties()->set_Company(u"Contoso");
doc->get_BuiltInDocumentProperties()->set_Title(u"Quarterly report");

// Removing personal information also sets the document's privacy flag for subsequent saves.
doc->RemoveDocumentInformation(RemoveDocumentInformationType::RemovePersonalInformation);
```

Shows how to keep all information or remove all supported categories from a document.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);
builder->Writeln(u"Visible content.");
builder->get_Font()->set_Hidden(true);
builder->Writeln(u"Hidden content.");
doc->get_CustomDocumentProperties()->Add(u"Review status", System::String(u"Draft"));

System::SharedPtr<Aspose::Words::Document> unchanged = doc->Clone();
unchanged->RemoveDocumentInformation(RemoveDocumentInformationType::None);

doc->RemoveDocumentInformation(RemoveDocumentInformationType::All);
```
## See Also

* Namespace [Aspose::Words](../)
* Library [Aspose.Words for C++](../../)
