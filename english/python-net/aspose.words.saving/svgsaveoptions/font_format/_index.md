---
title: SvgSaveOptions.font_format property
linktitle: font_format property
articleTitle: font_format property
second_title: Aspose.Words for Python
description: "SvgSaveOptions.font_format property. Gets or sets [ExportFontFormat](../../exportfontformat/) used for font exporting"
type: docs
weight: 901
url: /python-net/aspose.words.saving/svgsaveoptions/font_format/
---

## SvgSaveOptions.font_format property

Gets or sets [ExportFontFormat](../../exportfontformat/) used for font exporting.
Default value is [ExportFontFormat.WOFF](../../exportfontformat/#WOFF).



```python
@property
def font_format(self) -> aspose.words.saving.ExportFontFormat:
    ...

@font_format.setter
def font_format(self, value: aspose.words.saving.ExportFontFormat):
    ...

```

### Remarks

Has effect only if [SvgSaveOptions.text_output_mode](../text_output_mode/) is [SvgTextOutputMode.USE_WEB_FONTS](../../svgtextoutputmode/#USE_WEB_FONTS).



### Examples

Shows how to export SVG text with linked or embedded TrueType web fonts.

```python
doc = aw.Document()
doc.font_settings = aw.fonts.FontSettings()
doc.font_settings.set_fonts_sources(
    sources=[aw.fonts.FileFontSource(file_path=FONTS_DIR + "Arvo-Regular.ttf")]
)

builder = aw.DocumentBuilder(doc=doc)
builder.font.name = "Arvo"
builder.write("Text with a web font.")

options = aw.saving.SvgSaveOptions()
options.text_output_mode = aw.saving.SvgTextOutputMode.USE_WEB_FONTS
options.font_format = aw.saving.ExportFontFormat.TTF
options.export_embedded_fonts = False

# Save the font as a separate file referenced by the SVG.
linked_svg_path = ARTIFACTS_DIR + "SvgSaveOptions.UseWebFonts.Linked.svg"
doc.save(file_name=linked_svg_path, save_options=options)

# Embed the font in the SVG as a Base64 data URI.
embedded_svg_path = ARTIFACTS_DIR + "SvgSaveOptions.UseWebFonts.Embedded.svg"
options.export_embedded_fonts = True
doc.save(file_name=embedded_svg_path, save_options=options)
```

### See Also

* module [aspose.words.saving](../../)
* class [SvgSaveOptions](../)

