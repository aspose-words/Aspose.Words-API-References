---
title: Aspose::Words::CleanupOptions class
linktitle: CleanupOptions
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::CleanupOptions class. Allows to specify options for document cleaning. To learn more, visit the Clean Up a Document documentation article in C++.'
type: docs
weight: 10000
url: /cpp/aspose.words/cleanupoptions/
---
## CleanupOptions class


Allows to specify options for document cleaning. 
To learn more, visit the [Clean Up a Document](https://docs.aspose.com/words/cpp/clean-up-a-document/) documentation article.

```cpp
class CleanupOptions : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [CleanupOptions](./cleanupoptions/)() |  |
| [get_DuplicateStyle](./get_duplicatestyle/)() const | Gets/sets a flag indicating whether duplicate styles should be removed from document. Default value is **false**. |
| [get_SymbolicFonts](./get_symbolicfonts/)() const | Specifies that symbolic fonts (Symbol, Wingdings, etc...) should be replaced using appropriate Unicode fonts. Default value is **false**. |
| [get_UnusedBuiltinStyles](./get_unusedbuiltinstyles/)() const | Specifies that unused [BuiltIn](../style/get_builtin/) styles should be removed from document. Default value is **false**. |
| [get_UnusedLists](./get_unusedlists/)() const | Specifies whether unused list and list definitions should be removed from document. Default value is **true**. |
| [get_UnusedStyles](./get_unusedstyles/)() const | Specifies whether unused styles should be removed from document. Default value is **true**. |
| [set_DuplicateStyle](./set_duplicatestyle/)(bool) | Gets/sets a flag indicating whether duplicate styles should be removed from document. Default value is **false**. |
| [set_SymbolicFonts](./set_symbolicfonts/)(bool) | Specifies that symbolic fonts (Symbol, Wingdings, etc...) should be replaced using appropriate Unicode fonts. Default value is **false**. |
| [set_UnusedBuiltinStyles](./set_unusedbuiltinstyles/)(bool) | Specifies that unused [BuiltIn](../style/get_builtin/) styles should be removed from document. Default value is **false**. |
| [set_UnusedLists](./set_unusedlists/)(bool) | Specifies whether unused list and list definitions should be removed from document. Default value is **true**. |
| [set_UnusedStyles](./set_unusedstyles/)(bool) | Specifies whether unused styles should be removed from document. Default value is **true**. |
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

* Namespace [Aspose::Words](../)
* Library [Aspose.Words for C++](../../)
