---
title: SvgSaveOptions.export_embedded_fonts property
linktitle: export_embedded_fonts property
articleTitle: export_embedded_fonts property
second_title: Aspose.Words for Python
description: "SvgSaveOptions.export_embedded_fonts property. Specifies whether fonts should be embedded into the SVG document in Base64 encoding"
type: docs
weight: 301
url: /python-net/aspose.words.saving/svgsaveoptions/export_embedded_fonts/
---

## SvgSaveOptions.export_embedded_fonts property

Specifies whether fonts should be embedded into the SVG document in Base64 encoding.
Default is ``False``.



```python
@property
def export_embedded_fonts(self) -> bool:
    ...

@export_embedded_fonts.setter
def export_embedded_fonts(self, value: bool):
    ...

```

### Remarks

Has effect only if [SvgSaveOptions.text_output_mode](../text_output_mode/) is [SvgTextOutputMode.USE_WEB_FONTS](../../svgtextoutputmode/#USE_WEB_FONTS).

By default, fonts are saved as separate files and the ``@font-face`` at-rules refer to them.
Use [SvgSaveOptions.resources_folder](../resources_folder/) to specify where the font files are saved. If this option is set
to ``True``, fonts are embedded into the ``@font-face`` at-rules in Base64 encoding instead.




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

