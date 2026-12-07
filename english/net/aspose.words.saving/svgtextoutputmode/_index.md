---
title: SvgTextOutputMode Enum
linktitle: SvgTextOutputMode
articleTitle: SvgTextOutputMode
second_title: Aspose.Words for .NET
description: Discover Aspose.Words.Saving.SvgTextOutputMode enum to customize text rendering in SVG format, enhancing document presentation and visual appeal.
type: docs
weight: 6540
url: /net/aspose.words.saving/svgtextoutputmode/
---
## SvgTextOutputMode enumeration

Allows to specify how text inside a document should be rendered when saving in SVG format.

```csharp
public enum SvgTextOutputMode
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| UseSvgFonts | `0` | SVG fonts are used to render text. |
| UseTargetMachineFonts | `1` | Fonts installed on the target machine are used to render text. |
| UsePlacedGlyphs | `2` | Text is rendered using curves. |
| UseWebFonts | `3` | Fonts used in the document are attached to the output SVG via the CSS 3 `@font-face` at-rule, so text looks the same regardless of the fonts installed on the target machine. |

## Examples

Shows how to mimic the properties of images when converting a .docx document to .svg.

```csharp
Document doc = new Document(MyDir + "Document.docx");

// Configure the SvgSaveOptions object to save with no page borders or selectable text.
SvgSaveOptions options = new SvgSaveOptions
{
    FitToViewPort = true,
    ShowPageBorder = false,
    TextOutputMode = SvgTextOutputMode.UsePlacedGlyphs
};

doc.Save(ArtifactsDir + "SvgSaveOptions.SaveLikeImage.svg", options);
```

Shows how to export SVG text with linked or embedded TrueType web fonts.

```csharp
Document doc = new Document();
doc.FontSettings = new FontSettings();
doc.FontSettings.SetFontsSources(new FontSourceBase[] { new FileFontSource(FontsDir + "Arvo-Regular.ttf") });

DocumentBuilder builder = new DocumentBuilder(doc);
builder.Font.Name = "Arvo";
builder.Write("Text with a web font.");

SvgSaveOptions options = new SvgSaveOptions
{
    TextOutputMode = SvgTextOutputMode.UseWebFonts,
    FontFormat = ExportFontFormat.Ttf,
    ExportEmbeddedFonts = false
};

// Save the font as a separate file referenced by the SVG.
string linkedSvgPath = ArtifactsDir + "SvgSaveOptions.UseWebFonts.Linked.svg";
doc.Save(linkedSvgPath, options);

// Embed the font in the SVG as a Base64 data URI.
string embeddedSvgPath = ArtifactsDir + "SvgSaveOptions.UseWebFonts.Embedded.svg";
options.ExportEmbeddedFonts = true;
doc.Save(embeddedSvgPath, options);
```

### See Also

* namespace [Aspose.Words.Saving](../../aspose.words.saving/)
* assembly [Aspose.Words](../../)
