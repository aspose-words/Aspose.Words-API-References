---
title: Aspose::Words::LoadFormat enum
linktitle: LoadFormat
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::LoadFormat enum. Indicates the format of the document that is to be loaded in C++.'
type: docs
weight: 97000
url: /cpp/aspose.words/loadformat/
---
## LoadFormat enum


Indicates the format of the document that is to be loaded.

```cpp
enum class LoadFormat : int
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Auto | 0 | Instructs Aspose.Words to recognize the format automatically. |
| Azw3 | 54 | AZW3 format. Used by Amazon Kindle readers. |
| Chm | 53 | CHM (Compiled HTML Help) format. |
| Doc | 10 | Microsoft Word 95 or Word 97 - 2003 Document. |
| DocPreWord60 | 12 | The document is in pre-Word 95 format. Aspose.Words does not currently support loading such documents. |
| Docm | 21 | Office Open XML WordprocessingML Macro-Enabled Document. |
| Docx | 20 | Office Open XML WordprocessingML Document (macro-free). |
| Dot | 11 | Microsoft Word 95 or Word 97 - 2003 Template. |
| Dotm | 23 | Office Open XML WordprocessingML Macro-Enabled Template. |
| Dotx | 22 | Office Open XML WordprocessingML Template (macro-free). |
| Epub | 55 | EPUB format. |
| FlatOpc | 24 | Office Open XML WordprocessingML stored in a flat XML file instead of a ZIP package. |
| FlatOpcMacroEnabled | 25 | Office Open XML WordprocessingML Macro-Enabled Document stored in a flat XML file instead of a ZIP package. |
| FlatOpcTemplate | 26 | Office Open XML WordprocessingML Template (macro-free) stored in a flat XML file instead of a ZIP package. |
| FlatOpcTemplateMacroEnabled | 27 | Office Open XML WordprocessingML Macro-Enabled Template stored in a flat XML file instead of a ZIP package. |
| Html | 50 | HTML format. |
| Hwp | 66 | Hancom Hangul (HWP 5.0) binary document. Load only. |
| Markdown | 63 | Markdown text document. |
| Mhtml | 51 | MHTML (Web archive) format. |
| Mobi | 52 | MOBI format. Used by MobiPocket reader and Amazon Kindle readers. |
| MsWorks | 8 | Microsoft Works 8 Document. |
| Odt | 60 | ODF Text Document. |
| Ott | 61 | ODF Text Document Template. |
| Pdf | 64 | Pdf document. |
| Rtf | 30 | RTF format. |
| Text | 62 | Plain Text. |
| Unknown | 255 | Unrecognized format, cannot be loaded by Aspose.Words. |
| WordML | 31 | Microsoft Word 2003 WordprocessingML format. |
| WordPerfect | 68 | WordPerfect 6.x or later document. |
| Xml | 65 | XML document. |

## Examples


Shows how to use the [FileFormatUtil](../fileformatutil/) methods to detect the format of a document.

```cpp
// Load a document from a file that is missing a file extension, and then detect its file format.
{
    System::SharedPtr<System::IO::FileStream> docStream = System::IO::File::OpenRead(get_MyDir() + u"Word document with missing file extension");
    System::SharedPtr<Aspose::Words::FileFormatInfo> info = FileFormatUtil::DetectFileFormat(docStream);
    Aspose::Words::LoadFormat loadFormat = info->get_LoadFormat();

    ASSERT_EQ(loadFormat, LoadFormat::Doc);

    // Below are two methods of converting a LoadFormat to its corresponding SaveFormat.
    // 1 -  Get the file extension string for the LoadFormat, then get the corresponding SaveFormat from that string:
    System::String fileExtension = FileFormatUtil::LoadFormatToExtension(loadFormat);
    Aspose::Words::SaveFormat saveFormat = FileFormatUtil::ExtensionToSaveFormat(fileExtension);

    // 2 -  Convert the LoadFormat directly to its SaveFormat:
    saveFormat = FileFormatUtil::LoadFormatToSaveFormat(loadFormat);

    // Load a document from the stream, and then save it to the automatically detected file extension.
    auto doc = System::MakeObject<Aspose::Words::Document>(docStream);

    ASSERT_EQ(FileFormatUtil::SaveFormatToExtension(saveFormat), u".doc");

    doc->Save(get_ArtifactsDir() + u"File.SaveToDetectedFileFormat" + FileFormatUtil::SaveFormatToExtension(saveFormat));
}
```

Shows how to specify a base URI when opening an html document.

```cpp
// Suppose we want to load an .html document that contains an image linked by a relative URI
// while the image is in a different location. In that case, we will need to resolve the relative URI into an absolute one.
// We can provide a base URI using an HtmlLoadOptions object.
auto loadOptions = System::MakeObject<Aspose::Words::Loading::HtmlLoadOptions>(LoadFormat::Html, u"", get_ImageDir());

ASSERT_EQ(loadOptions->get_LoadFormat(), LoadFormat::Html);

auto doc = System::MakeObject<Aspose::Words::Document>(get_MyDir() + u"Missing image.html", loadOptions);

// While the image was broken in the input .html, our custom base URI helped us repair the link.
auto imageShape = System::ExplicitCast<Aspose::Words::Drawing::Shape>(doc->GetChildNodes(NodeType::Shape, true)->idx_get(0));
ASSERT_TRUE(imageShape->get_IsImage());

// This output document will display the image that was missing.
doc->Save(get_ArtifactsDir() + u"HtmlLoadOptions.BaseUri.docx");
```

Shows how to load a Hancom Hangul document.

```cpp
System::SharedPtr<Aspose::Words::FileFormatInfo> info = FileFormatUtil::DetectFileFormat(get_MyDir() + u"HWP document.hwp");
ASSERT_EQ(info->get_LoadFormat(), LoadFormat::Hwp);

auto loadOptions = System::MakeObject<Aspose::Words::Loading::LoadOptions>();
loadOptions->set_LoadFormat(LoadFormat::Hwp);
auto doc = System::MakeObject<Aspose::Words::Document>(get_MyDir() + u"HWP document.hwp", loadOptions);

doc->Save(get_ArtifactsDir() + u"LoadOptions.LoadHwp.docx");
```

Shows how to load a WordPerfect document.

```cpp
System::SharedPtr<Aspose::Words::FileFormatInfo> info = FileFormatUtil::DetectFileFormat(get_MyDir() + u"WordPerfect document.wpd");
ASSERT_EQ(info->get_LoadFormat(), LoadFormat::WordPerfect);

auto loadOptions = System::MakeObject<Aspose::Words::Loading::LoadOptions>();
loadOptions->set_LoadFormat(LoadFormat::WordPerfect);
auto doc = System::MakeObject<Aspose::Words::Document>(get_MyDir() + u"WordPerfect document.wpd", loadOptions);

doc->Save(get_ArtifactsDir() + u"LoadOptions.LoadWordPerfect.docx");
```
## See Also

* Namespace [Aspose::Words](../)
* Library [Aspose.Words for C++](../../)
