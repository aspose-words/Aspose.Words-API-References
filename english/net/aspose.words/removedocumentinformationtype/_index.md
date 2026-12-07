---
title: RemoveDocumentInformationType Enum
linktitle: RemoveDocumentInformationType
articleTitle: RemoveDocumentInformationType
second_title: Aspose.Words for .NET
description: Aspose.Words.RemoveDocumentInformationType enum. Specifies the kinds of information that can be removed from a document by RemoveDocumentInformation.
type: docs
weight: 5360
url: /net/aspose.words/removedocumentinformationtype/
---
## RemoveDocumentInformationType enumeration

Specifies the kinds of information that can be removed from a document by [`RemoveDocumentInformation`](../document/removedocumentinformation/).

```csharp
public enum RemoveDocumentInformationType
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| None | `0` | Specifies that no information should be removed. |
| Comments | `1` | Removes all comments, including their replies, from the document. |
| Revisions | `2` | Accepts all tracked revisions and turns off revision tracking (as Microsoft Word does). |
| DocumentProperties | `4` | Removes all custom document properties and clears the personal built-in document properties (author, company, manager, keywords, title, comments, category, content status, hyperlink base, last saved by) as well as the last printed time. |
| RemovePersonalInformation | `8` | Removes personal information (author, company, manager, last saved by and the e-mail related custom document properties) and sets the [`RemovePersonalInformation`](../document/removepersonalinformation/) flag, so that the information stays removed on subsequent saves. The title and the save/create times are left intact. |
| CustomXmlData | `16` | Removes all custom XML data parts from the document. |
| HeadersFootersAndWatermarks | `32` | Removes all headers and footers from every section of the document. This also removes watermarks, because watermarks are stored inside headers and footers. |
| HiddenText | `64` | Removes all runs that are formatted as hidden text (as Microsoft Word does). Hidden paragraph marks are made visible instead of being removed. |
| HiddenShapes | `128` | Removes all hidden shapes and group shapes from the document. |
| All | `255` | Removes all supported kinds of information from the document. |

## Remarks

This enumeration mirrors a subset of the Word VBA `WdRemoveDocInfoType` enumeration that corresponds to the "Inspect Document" feature of Microsoft Word.

More than one value can be combined with the bitwise OR operator, for example `RemoveDocumentInformationType.Comments | RemoveDocumentInformationType.Revisions`.

## Examples

Shows how to remove comments and document properties and accept tracked changes in one operation.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Write("Original content. ");

Comment comment = new Comment(doc, "Reviewer", "R", new DateTime(2026, 12, 1));
comment.SetText("Please review this document.");
builder.CurrentParagraph.AppendChild(comment);

doc.BuiltInDocumentProperties.Author = "Author";
doc.CustomDocumentProperties.Add("Review status", "Draft");

doc.TrackRevisions = true;
doc.StartTrackRevisions("Reviewer", new DateTime(2026, 12, 1));
builder.Writeln("Reviewed content.");
doc.StopTrackRevisions();

// Combine the categories to clean up in a single call.
doc.RemoveDocumentInformation(RemoveDocumentInformationType.Comments |
                              RemoveDocumentInformationType.Revisions |
                              RemoveDocumentInformationType.DocumentProperties);

string outputPath = ArtifactsDir + "Document.RemoveDocumentInformation.docx";
doc.Save(outputPath);
```

Shows how to remove hidden text and shapes while keeping visible content.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Visible text.");
builder.Font.Hidden = true;
builder.Writeln("Hidden text.");
builder.Font.Hidden = false;

Shape visibleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
Shape hiddenShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
hiddenShape.Hidden = true;

doc.RemoveDocumentInformation(RemoveDocumentInformationType.HiddenText |
                              RemoveDocumentInformationType.HiddenShapes);
```

Shows how to remove custom XML parts, headers, footers, and watermarks from a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Document body.");
builder.MoveToHeaderFooter(HeaderFooterType.HeaderPrimary);
builder.Write("Draft header.");
builder.MoveToHeaderFooter(HeaderFooterType.FooterPrimary);
builder.Write("Draft footer.");
doc.Watermark.SetText("Draft");
doc.CustomXmlParts.Add(Guid.NewGuid().ToString("B"), "<review><status>Draft</status></review>");

doc.RemoveDocumentInformation(RemoveDocumentInformationType.CustomXmlData |
                              RemoveDocumentInformationType.HeadersFootersAndWatermarks);
```

Shows how to clear personal information from a document while retaining its title.

```csharp
Document doc = new Document();
doc.BuiltInDocumentProperties.Author = "Jane Doe";
doc.BuiltInDocumentProperties.Company = "Contoso";
doc.BuiltInDocumentProperties.Title = "Quarterly report";

// Removing personal information also sets the document's privacy flag for subsequent saves.
doc.RemoveDocumentInformation(RemoveDocumentInformationType.RemovePersonalInformation);
```

Shows how to keep all information or remove all supported categories from a document.

```csharp
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
builder.Writeln("Visible content.");
builder.Font.Hidden = true;
builder.Writeln("Hidden content.");
doc.CustomDocumentProperties.Add("Review status", "Draft");

Document unchanged = doc.Clone();
unchanged.RemoveDocumentInformation(RemoveDocumentInformationType.None);

doc.RemoveDocumentInformation(RemoveDocumentInformationType.All);
```

### See Also

* namespace [Aspose.Words](../../aspose.words/)
* assembly [Aspose.Words](../../)
