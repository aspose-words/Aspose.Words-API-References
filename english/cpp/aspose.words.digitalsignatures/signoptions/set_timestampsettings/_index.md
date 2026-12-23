---
title: Aspose::Words::DigitalSignatures::SignOptions::set_TimestampSettings method
linktitle: set_TimestampSettings
second_title: Aspose.Words for C++ API Reference
description: 'Aspose::Words::DigitalSignatures::SignOptions::set_TimestampSettings method. Specifies settings for timestamping the digital signature using an RFC 3161 timestamp authority (TSA). The default value is null and the digital signature will not be time-stamped in C++.'
type: docs
weight: 16251
url: /cpp/aspose.words.digitalsignatures/signoptions/set_timestampsettings/
---
## SignOptions::set_TimestampSettings method


Specifies settings for timestamping the digital signature using an RFC 3161 timestamp authority (TSA). The default value is **null** and the digital signature will not be time-stamped.

```cpp
void Aspose::Words::DigitalSignatures::SignOptions::set_TimestampSettings(const System::SharedPtr<Aspose::Words::DigitalSignatures::DigitalSignatureTimestampSettings> & value)
```

## Remarks


When this property is set to a valid [DigitalSignatureTimestampSettings](../../digitalsignaturetimestampsettings/) object, and [XmlDsigLevel](../get_xmldsiglevel/) is set to [XAdEsT](../../xmldsiglevel/) or higher, the digital signature will be time-stamped.

This is only relevant for the following document formats: DOC, DOCX, and XPS. It is ignored in other document formats, which always produce a signature without a timestamp.
## Examples


Shows how to sign a document with timestamping using [DigitalSignatureUtil](../../digitalsignatureutil/).

```cpp
auto signOptions = System::MakeObject<Aspose::Words::DigitalSignatures::SignOptions>();
signOptions->set_XmlDsigLevel(XmlDsigLevel::XAdEsT);
signOptions->set_TimestampSettings(System::MakeObject<Aspose::Words::DigitalSignatures::DigitalSignatureTimestampSettings>(u"https://freetsa.org/tsr", u"JohnDoe", u"MyPassword"));

System::SharedPtr<Aspose::Words::DigitalSignatures::CertificateHolder> cert = CertificateHolder::Create(get_MyDir() + u"morzal.pfx", u"aw");

DigitalSignatureUtil::Sign(get_MyDir() + u"Digitally signed.docx", get_ArtifactsDir() + u"DigitalSignatureUtil.Timestamped.docx", cert, signOptions);

auto signedDoc = System::MakeObject<Aspose::Words::Document>(System::String(get_ArtifactsDir() + u"DigitalSignatureUtil.Timestamped.docx"));

ASSERT_EQ(signedDoc->get_DigitalSignatures()->get_Count(), 1);
ASSERT_TRUE(signedDoc->get_DigitalSignatures()->idx_get(0)->get_IsValid());

// Verify timestamp settings are applied.
ASSERT_EQ(signOptions->get_TimestampSettings()->get_ServerUrl(), u"https://freetsa.org/tsr");
ASSERT_EQ(signOptions->get_TimestampSettings()->get_UserName(), u"JohnDoe");
ASSERT_EQ(signOptions->get_TimestampSettings()->get_Password(), u"MyPassword");
ASPOSE_ASSERT_EQ(signOptions->get_TimestampSettings()->get_Timeout().get_TotalSeconds(), 100.0);

// Test with custom timeout.
signOptions->set_TimestampSettings(System::MakeObject<Aspose::Words::DigitalSignatures::DigitalSignatureTimestampSettings>(u"https://freetsa.org/tsr", u"JohnDoe", u"MyPassword", System::TimeSpan::FromMinutes(30)));

ASPOSE_ASSERT_EQ(signOptions->get_TimestampSettings()->get_Timeout().get_TotalSeconds(), 1800.0);
```
## See Also

* [get_TimestampSettings](../get_timestampsettings/)

* Class [DigitalSignatureTimestampSettings](../../digitalsignaturetimestampsettings/)
* Class [SignOptions](../)
* Namespace [Aspose::Words::DigitalSignatures](../../)
* Library [Aspose.Words for C++](../../../)
