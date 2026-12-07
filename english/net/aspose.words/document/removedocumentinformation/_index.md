---
title: Document.RemoveDocumentInformation
linktitle: RemoveDocumentInformation
articleTitle: RemoveDocumentInformation
second_title: Aspose.Words for .NET
description: Document RemoveDocumentInformation method. Removes the specified kinds of information from the document.
type: docs
weight: 730
url: /net/aspose.words/document/removedocumentinformation/
---
## Document.RemoveDocumentInformation method

Removes the specified kinds of information from the document.

```csharp
public void RemoveDocumentInformation(RemoveDocumentInformationType type)
```

| Parameter | Type | Description |
| --- | --- | --- |
| type | RemoveDocumentInformationType | Specifies which kinds of information to remove. |

## Remarks

This method is the counterpart of the Microsoft Word "Inspect Document" feature and of the Word VBA `Document.RemoveDocumentInformation` method. It removes the selected kinds of information immediately.

When RemovePersonalInformation is specified, the [`RemovePersonalInformation`](../removepersonalinformation/) flag is set, so that the personal information stays removed on subsequent saves of the document (as Microsoft Word does).

Not every kind of information that Word can inspect is supported by this edition; see [`RemoveDocumentInformationType`](../../removedocumentinformationtype/) for the supported categories.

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

### See Also

* enum [RemoveDocumentInformationType](../../removedocumentinformationtype/)
* property [RemovePersonalInformation](../removepersonalinformation/)
* class [Document](../)
* namespace [Aspose.Words](../../../aspose.words/)
* assembly [Aspose.Words](../../../)
