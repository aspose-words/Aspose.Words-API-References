---
title: Aspose::Words::Saving::SvgSaveOptions::set_ExportEmbeddedFonts method
linktitle: set_ExportEmbeddedFonts
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Saving::SvgSaveOptions::set_ExportEmbeddedFonts method. Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is  in C++.'
type: docs
weight: 11500
url: /cpp/aspose.words.saving/svgsaveoptions/set_exportembeddedfonts/
---
## SvgSaveOptions::set_ExportEmbeddedFonts method


Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is .

```cpp
void Aspose::Words::Saving::SvgSaveOptions::set_ExportEmbeddedFonts(bool value)
```

## Remarks


Has effect only if [TextOutputMode](../get_textoutputmode/) is [UseWebFonts](../../svgtextoutputmode/).

By default, fonts are saved as separate files and the **@font-face** at-rules refer to them. Use [ResourcesFolder](../get_resourcesfolder/) to specify where the font files are saved. If this option is set to , fonts are embedded into the **@font-face** at-rules in Base64 encoding instead.
## See Also

* [get_ExportEmbeddedFonts](../get_exportembeddedfonts/)

* Class [SvgSaveOptions](../)
* Namespace [Aspose::Words::Saving](../../)
* Library [Aspose.Words for C++](../../../)
