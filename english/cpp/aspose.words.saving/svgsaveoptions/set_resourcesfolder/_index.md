---
title: Aspose::Words::Saving::SvgSaveOptions::set_ResourcesFolder method
linktitle: set_ResourcesFolder
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Saving::SvgSaveOptions::set_ResourcesFolder method. Specifies the physical folder where resources (images and fonts) are saved when exporting a document to Svg format. Default is  in C++.'
type: docs
weight: 16000
url: /cpp/aspose.words.saving/svgsaveoptions/set_resourcesfolder/
---
## SvgSaveOptions::set_ResourcesFolder method


Specifies the physical folder where resources (images and fonts) are saved when exporting a document to Svg format. Default is .

```cpp
void Aspose::Words::Saving::SvgSaveOptions::set_ResourcesFolder(const System::String & value)
```

## Remarks


Has effect on images only if [ExportEmbeddedImages](../get_exportembeddedimages/) property is , and on fonts only if [TextOutputMode](../get_textoutputmode/) is [UseWebFonts](../../svgtextoutputmode/) and [ExportEmbeddedFonts](../get_exportembeddedfonts/) is .

When you save a [Document](../../../aspose.words/document/) in SVG format, Aspose.Words needs to save all resources used in the document as standalone files. [ResourcesFolder](../get_resourcesfolder/) allows you to specify where the resources will be saved and [ResourcesFolderAlias](../get_resourcesfolderalias/) allows to specify how the resource URIs will be constructed.

If you save a document into a file and provide a file name, Aspose.Words, by default, saves the resources in the same folder where the document file is saved. Use [ResourcesFolder](../get_resourcesfolder/) to override this behavior.

If you save a document into a stream, Aspose.Words does not have a folder where to save the resources, but still needs to save the resources somewhere. In this case, you need to specify an accessible folder in the [ResourcesFolder](../get_resourcesfolder/) property.
[ResourcesFolderAlias](../get_resourcesfolderalias/)
## See Also

* [get_ResourcesFolder](../get_resourcesfolder/)

* Class [SvgSaveOptions](../)
* Namespace [Aspose::Words::Saving](../../)
* Library [Aspose.Words for C++](../../../)
