---
title: SvgSaveOptions.ExportEmbeddedFonts
linktitle: ExportEmbeddedFonts
articleTitle: ExportEmbeddedFonts
second_title: Aspose.Words for .NET
description: SvgSaveOptions ExportEmbeddedFonts property. Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is false.
type: docs
weight: 20
url: /net/aspose.words.saving/svgsaveoptions/exportembeddedfonts/
---
## SvgSaveOptions.ExportEmbeddedFonts property

Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is `false`.

```csharp
public bool ExportEmbeddedFonts { get; set; }
```

## Remarks

Has effect only if [`TextOutputMode`](../textoutputmode/) is UseWebFonts.

By default, fonts are saved as separate files and the `@font-face` at-rules refer to them. Use [`ResourcesFolder`](../resourcesfolder/) to specify where the font files are saved. If this option is set to `true`, fonts are embedded into the `@font-face` at-rules in Base64 encoding instead.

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

* class [SvgSaveOptions](../)
* namespace [Aspose.Words.Saving](../../../aspose.words.saving/)
* assembly [Aspose.Words](../../../)
