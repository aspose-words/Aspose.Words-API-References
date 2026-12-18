---
title: SvgSaveOptions.resources_folder property
linktitle: resources_folder property
articleTitle: resources_folder property
second_title: Aspose.Words for Python
description: "SvgSaveOptions.resources_folder property. Specifies the physical folder where resources (images and fonts) are saved when exporting a document to Svg format"
type: docs
weight: 2400
url: /python-net/aspose.words.saving/svgsaveoptions/resources_folder/
---

## SvgSaveOptions.resources_folder property

Specifies the physical folder where resources (images and fonts) are saved when exporting a document
to Svg format.
Default is ``None``.



```python
@property
def resources_folder(self) -> str:
    ...

@resources_folder.setter
def resources_folder(self, value: str):
    ...

```

### Remarks

Has effect on images only if [SvgSaveOptions.export_embedded_images](../export_embedded_images/) property is ``False``,
and on fonts only if [SvgSaveOptions.text_output_mode](../text_output_mode/) is [SvgTextOutputMode.USE_WEB_FONTS](../../svgtextoutputmode/#USE_WEB_FONTS) and
[SvgSaveOptions.export_embedded_fonts](../export_embedded_fonts/) is ``False``.

When you save a [Document](../../../aspose.words/document/) in SVG format, Aspose.Words needs to save all
resources used in the document as standalone files. [SvgSaveOptions.resources_folder](./)
allows you to specify where the resources will be saved and [SvgSaveOptions.resources_folder_alias](../resources_folder_alias/)
allows to specify how the resource URIs will be constructed.

If you save a document into a file and provide a file name, Aspose.Words, by default, saves the
resources in the same folder where the document file is saved. Use [SvgSaveOptions.resources_folder](./)
to override this behavior.

If you save a document into a stream, Aspose.Words does not have a folder where to save the resources,
but still needs to save the resources somewhere. In this case, you need to specify an accessible folder
in the [SvgSaveOptions.resources_folder](./) property.




### Examples

Shows how to manipulate and print the URIs of linked resources created while converting a document to .svg.

```python
doc = aw.Document(file_name=MY_DIR + 'Rendering.docx')
options = aw.saving.SvgSaveOptions()
options.save_format = aw.SaveFormat.SVG
options.export_embedded_images = False
options.resources_folder = ARTIFACTS_DIR + 'SvgResourceFolder'
options.resources_folder_alias = ARTIFACTS_DIR + 'SvgResourceFolderAlias'
options.show_page_border = False
options.resource_saving_callback = self.ResourceUriPrinter()
system_helper.io.Directory.create_directory(options.resources_folder_alias)
doc.save(file_name=ARTIFACTS_DIR + 'SvgSaveOptions.SvgResourceFolder.svg', save_options=options)
```

Shows how to manipulate and print the URIs of linked resources created while converting a document to .svg (ResourceUriPrinter).

```python
class ResourceUriPrinter(aw.saving.IResourceSavingCallback):

    def __init__(self):
        self.m_saved_resource_count = None

    def resource_saving(self, args):
        mSavedResourceCount = 0
        mSavedResourceCount += 1
        print(f'Resource #{mSavedResourceCount} "{args.resource_file_name}"')
        print('\t' + args.resource_file_uri)
```

### See Also

* module [aspose.words.saving](../../)
* class [SvgSaveOptions](../)
* property [SvgSaveOptions.resources_folder_alias](../resources_folder_alias/)

