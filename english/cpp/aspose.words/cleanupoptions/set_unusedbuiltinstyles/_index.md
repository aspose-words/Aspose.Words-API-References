---
title: Aspose::Words::CleanupOptions::set_UnusedBuiltinStyles method
linktitle: set_UnusedBuiltinStyles
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::CleanupOptions::set_UnusedBuiltinStyles method. Specifies that unused BuiltIn styles should be removed from document. Default value is false in C++.'
type: docs
weight: 10000
url: /cpp/aspose.words/cleanupoptions/set_unusedbuiltinstyles/
---
## CleanupOptions::set_UnusedBuiltinStyles method


Specifies that unused [BuiltIn](../../style/get_builtin/) styles should be removed from document. Default value is **false**.

```cpp
void Aspose::Words::CleanupOptions::set_UnusedBuiltinStyles(bool value)
```

## Examples


Shows how to remove all unused custom styles from a document.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();

doc->get_Styles()->Add(StyleType::List, u"MyListStyle1");
doc->get_Styles()->Add(StyleType::List, u"MyListStyle2");
doc->get_Styles()->Add(StyleType::Character, u"MyParagraphStyle1");
doc->get_Styles()->Add(StyleType::Character, u"MyParagraphStyle2");

// Combined with the built-in styles, the document now has eight styles.
// A custom style is marked as "used" while there is any text within the document
// formatted in that style. This means that the 4 styles we added are currently unused.
ASSERT_EQ(doc->get_Styles()->get_Count(), 8);

// Apply a custom character style, and then a custom list style. Doing so will mark them as "used".
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);
builder->get_Font()->set_Style(doc->get_Styles()->idx_get(u"MyParagraphStyle1"));
builder->Writeln(u"Hello world!");

System::SharedPtr<Aspose::Words::Lists::List> list = doc->get_Lists()->Add(doc->get_Styles()->idx_get(u"MyListStyle1"));
builder->get_ListFormat()->set_List(list);
builder->Writeln(u"Item 1");
builder->Writeln(u"Item 2");

// Now, there is one unused character style and one unused list style.
// The Cleanup() method, when configured with a CleanupOptions object, can target unused styles and remove them.
auto cleanupOptions = System::MakeObject<Aspose::Words::CleanupOptions>();
cleanupOptions->set_UnusedLists(true);
cleanupOptions->set_UnusedStyles(true);
cleanupOptions->set_UnusedBuiltinStyles(true);

doc->Cleanup(cleanupOptions);

ASSERT_EQ(doc->get_Styles()->get_Count(), 4);

// Removing every node that a custom style is applied to marks it as "unused" again.
// Rerun the Cleanup method to remove them.
doc->get_FirstSection()->get_Body()->RemoveAllChildren();
doc->Cleanup(cleanupOptions);

ASSERT_EQ(doc->get_Styles()->get_Count(), 2);
```
## See Also

* [get_UnusedBuiltinStyles](../get_unusedbuiltinstyles/)

* Class [CleanupOptions](../)
* Namespace [Aspose::Words](../../)
* Library [Aspose.Words for C++](../../../)
