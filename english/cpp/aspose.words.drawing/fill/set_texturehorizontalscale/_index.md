---
title: Aspose::Words::Drawing::Fill::set_TextureHorizontalScale method
linktitle: set_TextureHorizontalScale
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::Drawing::Fill::set_TextureHorizontalScale method. Sets the horizontal scale for tile texture fill in C++.'
type: docs
weight: 76334
url: /cpp/aspose.words.drawing/fill/set_texturehorizontalscale/
---
## Fill::set_TextureHorizontalScale method


Sets the horizontal scale for tile texture fill.

```cpp
void Aspose::Words::Drawing::Fill::set_TextureHorizontalScale(double value)
```

## Examples


Shows how to scale a tiled texture fill of a shape.

```cpp
auto doc = System::MakeObject<Aspose::Words::Document>();
auto builder = System::MakeObject<Aspose::Words::DocumentBuilder>(doc);

System::SharedPtr<Aspose::Words::Drawing::Shape> shape = builder->InsertShape(ShapeType::Rectangle, static_cast<double>(200), static_cast<double>(200));
shape->get_Fill()->PresetTextured(PresetTexture::Canvas);

System::SharedPtr<Aspose::Words::Drawing::Fill> fill = shape->get_Fill();

// Check whether the shape's fill is a tiled texture before scaling it.
if (fill->get_TextureTile())
{
    // A scale of 1 is equivalent to 100%. Values can exceed 100%.
    fill->set_TextureHorizontalScale(0.5);
    fill->set_TextureVerticalScale(2.15);
}

// Use the compliance option to define the shape using DML
// to keep the texture scale properties after the document saves.
auto saveOptions = System::MakeObject<Aspose::Words::Saving::OoxmlSaveOptions>();
saveOptions->set_Compliance(OoxmlCompliance::Iso29500_2008_Strict);
doc->Save(get_ArtifactsDir() + u"Shape.TextureTile.docx", saveOptions);
```
## See Also

* [get_TextureHorizontalScale](../get_texturehorizontalscale/)

* Class [Fill](../)
* Namespace [Aspose::Words::Drawing](../../)
* Library [Aspose.Words for C++](../../../)
