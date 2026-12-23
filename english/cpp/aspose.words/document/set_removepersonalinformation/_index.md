---
title: Aspose::Words::Document::set_RemovePersonalInformation method
linktitle: set_RemovePersonalInformation
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Document::set_RemovePersonalInformation method. Sets a flag indicating that Microsoft Word will remove all user information from comments, revisions and document properties upon saving the document in C++.'
type: docs
weight: 166000
url: /cpp/aspose.words/document/set_removepersonalinformation/
---
## Document::set_RemovePersonalInformation method


Sets a flag indicating that Microsoft Word will remove all user information from comments, revisions and document properties upon saving the document.

```cpp
void Aspose::Words::Document::set_RemovePersonalInformation(bool value)
```

## Examples


Shows how to enable the removal of personal information during a manual save.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);

// Insert some content with personal information.
doc->get_BuiltInDocumentProperties()->set_Author(u"John Doe");
doc->get_BuiltInDocumentProperties()->set_Company(u"Placeholder Inc.");

doc->StartTrackRevisions(doc->get_BuiltInDocumentProperties()->get_Author(), System::DateTime::get_Now());
builder->Write(u"Hello world!");
doc->StopTrackRevisions();

// This flag is equivalent to File -> Options -> Trust Center -> Trust Center Settings... ->
// Privacy Options -> "Remove personal information from file properties on save" in Microsoft Word.
doc->set_RemovePersonalInformation(saveWithoutPersonalInfo);

// This option will take effect during a save operation made using Aspose.Words.
// Personal data will be removed from our document with the flag set when we save it.
doc->Save(get_ArtifactsDir() + u"Document.RemovePersonalInformation.docx");
doc = System::MakeObject<Aspose::Words::Document>(System::String(get_ArtifactsDir() + u"Document.RemovePersonalInformation.docx"));

ASPOSE_ASSERT_EQ(doc->get_RemovePersonalInformation(), saveWithoutPersonalInfo);
ASSERT_EQ(doc->get_Revisions()->idx_get(0)->get_Author(), u"John Doe");
if (saveWithoutPersonalInfo)
{
    ASSERT_EQ(doc->get_BuiltInDocumentProperties()->get_Author(), u"");
    ASSERT_EQ(doc->get_BuiltInDocumentProperties()->get_Company(), u"");
}
else
{
    ASSERT_EQ(doc->get_BuiltInDocumentProperties()->get_Author(), u"John Doe");
    ASSERT_EQ(doc->get_BuiltInDocumentProperties()->get_Company(), u"Placeholder Inc.");
}
```
## See Also

* [get_RemovePersonalInformation](../get_removepersonalinformation/)

* Class [Document](../)
* Namespace [Aspose::Words](../../)
* Library [Aspose.Words for C++](../../../)
