---
title: SvgTextOutputMode enumeration
linktitle: SvgTextOutputMode enumeration
articleTitle: SvgTextOutputMode enumeration
second_title: Aspose.Words for Python
description: "aspose.words.saving.SvgTextOutputMode enumeration. Allows to specify how text inside a document should be rendered when saving in SVG format."
type: docs
weight: 16800
url: /python-net/aspose.words.saving/svgtextoutputmode/
---

## SvgTextOutputMode enumeration

Allows to specify how text inside a document should be rendered
when saving in SVG format.


### Members

| Name | Description |
| --- | --- |
| USE_SVG_FONTS | SVG fonts are used to render text. |
| USE_TARGET_MACHINE_FONTS | Fonts installed on the target machine are used to render text. |
| USE_PLACED_GLYPHS | Text is rendered using curves. |
| USE_WEB_FONTS | Fonts used in the document are attached to the output SVG via the CSS 3 ``@font-face`` at-rule, so text looks the same regardless of the fonts installed on the target machine. |

### Examples

Shows how to mimic the properties of images when converting a .docx document to .svg.

```python
doc = aw.Document(file_name=MY_DIR + 'Document.docx')
# Configure the SvgSaveOptions object to save with no page borders or selectable text.
options = aw.saving.SvgSaveOptions()
options.fit_to_view_port = True
options.show_page_border = False
options.text_output_mode = aw.saving.SvgTextOutputMode.USE_PLACED_GLYPHS
doc.save(file_name=ARTIFACTS_DIR + 'SvgSaveOptions.SaveLikeImage.svg', save_options=options)
```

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

* module [aspose.words.saving](../)

