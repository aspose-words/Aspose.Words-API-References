---
title: Aspose::Words::CleanupOptions::set_SymbolicFonts method
linktitle: set_SymbolicFonts
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::CleanupOptions::set_SymbolicFonts method. Specifies that symbolic fonts (Symbol, Wingdings, etc...) should be replaced using appropriate Unicode fonts. Default value is false in C++.'
type: docs
weight: 9500
url: /cpp/aspose.words/cleanupoptions/set_symbolicfonts/
---
## CleanupOptions::set_SymbolicFonts method


Specifies that symbolic fonts (Symbol, Wingdings, etc...) should be replaced using appropriate Unicode fonts. Default value is **false**.

```cpp
void Aspose::Words::CleanupOptions::set_SymbolicFonts(bool value)
```

## Examples


Shows how to replace text formatted with symbolic fonts (Symbol, Wingdings, etc.) with Unicode text.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>(System::String(get_MyDir() + u"Rendering.docx"));

// Symbolic fonts display characters with glyphs of their own. For example, the "Symbol" font
// displays the U+F057 character as "Ω", so the text loses its meaning without the font.
System::ArrayPtr<System::String> symbolicFonts = System::MakeArray<System::String>({u"Symbol", u"Wingdings"});
auto Describe = [](System::SharedPtr<Aspose::Words::Run> run) -> System::String
{
    return System::String::Format(u"\"{0}\" ({1}), font \"{2}\"", run->get_Text(), System::String::Join(u" ", run->get_Text().ToCharArray()->LINQ_Select(static_cast<System::Func<char16_t, System::String>>(static_cast<std::function<System::String(char16_t c)>>([](char16_t c) -> System::String
    {
        return System::String::Format(u"U+{0:X4}", (int32_t)c);
    })))), run->get_Font()->get_Name());
};

auto paragraphs = System::MakeObject<System::Collections::Generic::List<System::SharedPtr<Aspose::Words::Paragraph>>>();
for (auto&& run : System::IterateOver<Aspose::Words::Run>(doc->GetChildNodes(NodeType::Run, true)))
{
    if (!symbolicFonts->LINQ_Contains(run->get_Font()->get_Name()))
    {
        continue;
    }

    std::cout << System::String::Format(u"Before: {0}", Describe(run)) << std::endl;
    if (!paragraphs->Contains(run->get_ParentParagraph()))
    {
        paragraphs->Add(run->get_ParentParagraph());
    }
}

// Replace the symbolic text with the equivalent Unicode text formatted with appropriate Unicode fonts.
auto cleanupOptions = System::MakeObject<Aspose::Words::CleanupOptions>();
cleanupOptions->set_SymbolicFonts(true);
doc->Cleanup(cleanupOptions);

// The same paragraphs now show the symbols as regular Unicode characters, for example, "Ω" is U+03A9.
for (auto&& paragraph : paragraphs)
{
    for (auto&& run : System::IterateOver<Aspose::Words::Run>(paragraph->get_Runs()))
    {
        if (run->get_Text().ToCharArray()->LINQ_Any(static_cast<System::Func<char16_t, bool>>(static_cast<std::function<bool(char16_t c)>>([](char16_t c) -> bool
        {
            return c > 0x7F;
        }))))
        {
            std::cout << System::String::Format(u"After: {0}", Describe(run)) << std::endl;
        }
    }
}

doc->Save(get_ArtifactsDir() + u"CleanupOptions.SymbolicFonts.docx");
```
## See Also

* [get_SymbolicFonts](../get_symbolicfonts/)

* Class [CleanupOptions](../)
* Namespace [Aspose::Words](../../)
* Library [Aspose.Words for C++](../../../)
