---
title: Aspose::Words::Saving::SvgSaveOptions::get_ExportEmbeddedFonts method
linktitle: get_ExportEmbeddedFonts
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Saving::SvgSaveOptions::get_ExportEmbeddedFonts method. Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is  in C++.'
type: docs
weight: 2500
url: /cpp/aspose.words.saving/svgsaveoptions/get_exportembeddedfonts/
---
## SvgSaveOptions::get_ExportEmbeddedFonts method


Specifies whether fonts should be embedded into the SVG document in Base64 encoding. Default is .

```cpp
bool Aspose::Words::Saving::SvgSaveOptions::get_ExportEmbeddedFonts() const
```

## Remarks


Has effect only if [TextOutputMode](../get_textoutputmode/) is [UseWebFonts](../../svgtextoutputmode/).

By default, fonts are saved as separate files and the **@font-face** at-rules refer to them. Use [ResourcesFolder](../get_resourcesfolder/) to specify where the font files are saved. If this option is set to , fonts are embedded into the **@font-face** at-rules in Base64 encoding instead.
## See Also

* Class [SvgSaveOptions](../)
* Namespace [Aspose::Words::Saving](../../)
* Library [Aspose.Words for C++](../../../)
