---
title: SvgSaveOptions.FontFormat
linktitle: FontFormat
articleTitle: FontFormat
second_title: Aspose.Words for .NET
description: SvgSaveOptions FontFormat property. Gets or sets ExportFontFormat used for font exporting. Default value is Woff.
type: docs
weight: 50
url: /net/aspose.words.saving/svgsaveoptions/fontformat/
---
## SvgSaveOptions.FontFormat property

Gets or sets [`ExportFontFormat`](../../exportfontformat/) used for font exporting. Default value is Woff.

```csharp
public ExportFontFormat FontFormat { get; set; }
```

## Remarks

Has effect only if [`TextOutputMode`](../textoutputmode/) is UseWebFonts.

## Examples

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

* enum [ExportFontFormat](../../exportfontformat/)
* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
