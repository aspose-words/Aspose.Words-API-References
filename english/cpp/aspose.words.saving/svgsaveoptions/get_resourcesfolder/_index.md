---
title: Aspose::Words::Saving::SvgSaveOptions::get_ResourcesFolder method
linktitle: get_ResourcesFolder
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Saving::SvgSaveOptions::get_ResourcesFolder method. Specifies the physical folder where resources (images and fonts) are saved when exporting a document to Svg format. Default is  in C++.'
type: docs
weight: 6000
url: /cpp/aspose.words.saving/svgsaveoptions/get_resourcesfolder/
---
## SvgSaveOptions::get_ResourcesFolder method


Specifies the physical folder where resources (images and fonts) are saved when exporting a document to Svg format. Default is .

```cpp
System::String Aspose::Words::Saving::SvgSaveOptions::get_ResourcesFolder() const
```

## Remarks


Has effect on images only if [ExportEmbeddedImages](../get_exportembeddedimages/) property is , and on fonts only if [TextOutputMode](../get_textoutputmode/) is [UseWebFonts](../../svgtextoutputmode/) and [ExportEmbeddedFonts](../get_exportembeddedfonts/) is .

When you save a [Document](../../../aspose.words/document/) in SVG format, Aspose.Words needs to save all resources used in the document as standalone files. [ResourcesFolder](./) allows you to specify where the resources will be saved and [ResourcesFolderAlias](../get_resourcesfolderalias/) allows to specify how the resource URIs will be constructed.

If you save a document into a file and provide a file name, Aspose.Words, by default, saves the resources in the same folder where the document file is saved. Use [ResourcesFolder](./) to override this behavior.

If you save a document into a stream, Aspose.Words does not have a folder where to save the resources, but still needs to save the resources somewhere. In this case, you need to specify an accessible folder in the [ResourcesFolder](./) property.
[ResourcesFolderAlias](../get_resourcesfolderalias/)
## See Also

* Class [SvgSaveOptions](../)
* Namespace [Aspose::Words::Saving](../../)
* Library [Aspose.Words for C++](../../../)
