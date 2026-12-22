---
title: Aspose::Words::Layout::RevisionOptions::set_CommentColor method
linktitle: set_CommentColor
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Layout::RevisionOptions::set_CommentColor method. Allows to specify the color to be used for comments. Default value is Red in C++.'
type: docs
weight: 23000
url: /cpp/aspose.words.layout/revisionoptions/set_commentcolor/
---
## RevisionOptions::set_CommentColor method


Allows to specify the color to be used for comments. Default value is [Red](../../revisioncolor/).

```cpp
void Aspose::Words::Layout::RevisionOptions::set_CommentColor(Aspose::Words::Layout::RevisionColor value)
```

## Remarks

 If this property is set to [NoHighlight](../../revisioncolor/), the default color will be used for comments.
## Examples


Shows how to modify the appearance of revisions.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>(System::String(get_MyDir() + u"Revisions.docx"));

// Get the RevisionOptions object that controls the appearance of revisions.
System::SharedPtr<Aspose::Words::Layout::RevisionOptions> revisionOptions = doc->get_LayoutOptions()->get_RevisionOptions();

// Render insertion revisions in green and italic.
revisionOptions->set_InsertedTextColor(RevisionColor::Green);
revisionOptions->set_InsertedTextEffect(RevisionTextEffect::Italic);

// Render deletion revisions in red and bold.
revisionOptions->set_DeletedTextColor(RevisionColor::Red);
revisionOptions->set_DeletedTextEffect(RevisionTextEffect::Bold);

// The same text will appear twice in a movement revision:
// once at the departure point and once at the arrival destination.
// Render the text at the moved-from revision yellow with a double strike through
// and double-underlined blue at the moved-to revision.
revisionOptions->set_MovedFromTextColor(RevisionColor::Yellow);
revisionOptions->set_MovedFromTextEffect(RevisionTextEffect::DoubleStrikeThrough);
revisionOptions->set_MovedToTextColor(RevisionColor::ClassicBlue);
revisionOptions->set_MovedToTextEffect(RevisionTextEffect::DoubleUnderline);

// Render format revisions in dark red and bold.
revisionOptions->set_RevisedPropertiesColor(RevisionColor::DarkRed);
revisionOptions->set_RevisedPropertiesEffect(RevisionTextEffect::Bold);

// Place a thick dark blue bar on the left side of the page next to lines affected by revisions.
revisionOptions->set_RevisionBarsColor(RevisionColor::DarkBlue);
revisionOptions->set_RevisionBarsWidth(15.0f);

// Show revision marks and original text.
revisionOptions->set_ShowOriginalRevision(true);
revisionOptions->set_ShowRevisionMarks(true);

// Get movement, deletion, formatting revisions, and comments to show up in green balloons
// on the right side of the page.
revisionOptions->set_ShowInBalloons(ShowInBalloons::Format);
revisionOptions->set_CommentColor(RevisionColor::BrightGreen);

// These features are only applicable to formats such as .pdf or .jpg.
doc->Save(get_ArtifactsDir() + u"Revision.RevisionOptions.pdf");
```

Shows how to render comments of each author in a different color.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);

builder->Write(u"Hello world!");
auto comment = System::MakeObject<Aspose::Words::Comment>(doc, u"John Doe", u"J.D.", System::DateTime::get_Now());
comment->SetText(u"Comment from John.");
builder->get_CurrentParagraph()->AppendChild<System::SharedPtr<Aspose::Words::Comment>>(comment);

builder->Writeln();
builder->Write(u"Hello again!");
comment = System::MakeObject<Aspose::Words::Comment>(doc, u"Jane Doe", u"J.D.", System::DateTime::get_Now());
comment->SetText(u"Comment from Jane.");
builder->get_CurrentParagraph()->AppendChild<System::SharedPtr<Aspose::Words::Comment>>(comment);

// Similar to Microsoft Word, the "ByAuthor" color affects regular comments as well as revision comments.
// Comment balloons of different authors are rendered in different colors.
doc->get_LayoutOptions()->get_RevisionOptions()->set_CommentColor(RevisionColor::ByAuthor);

// This option is only applicable to formats such as .pdf or .jpg.
doc->Save(get_ArtifactsDir() + u"Revision.CommentColorByAuthor.pdf");
```
## See Also

* [get_CommentColor](../get_commentcolor/)

* Enum [RevisionColor](../../revisioncolor/)
* Class [RevisionOptions](../)
* Namespace [Aspose::Words::Layout](../../)
* Library [Aspose.Words for C++](../../../)
