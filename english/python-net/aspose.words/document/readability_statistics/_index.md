---
title: Document.readability_statistics property
linktitle: readability_statistics property
articleTitle: readability_statistics property
second_title: Aspose.Words for Python
description: "Document.readability_statistics property. Provides readability score information for the document."
type: docs
weight: 10800
url: /python-net/aspose.words/document/readability_statistics/
---

## Document.readability_statistics property

Provides readability score information for the document.


```python
@property
def readability_statistics(self) -> aspose.words.ReadabilityStatistics:
    ...

```

### Examples

Shows how to calculate and display the Flesch reading scores for a document.

```python
doc = aw.Document()
builder = aw.DocumentBuilder(doc=doc)
builder.writeln(
    "The implementation of artificial intelligence algorithms requires a comprehensive understanding of machine learning methodologies and statistical analysis techniques.")
builder.writeln(
    "Furthermore, the integration of neural networks into existing software architectures presents significant challenges for developers.")
builder.writeln(
    "This document serves as an illustrative example for calculating readability metrics using the Flesch reading ease formula.")
# Calculate readability statistics.
stats = doc.readability_statistics
# Verify that the scores are within expected valid ranges.
self.assertGreaterEqual(stats.flesch_reading_easy, 0)
self.assertLessEqual(stats.flesch_reading_easy, 190)
self.assertLessEqual(stats.flesch_kincaid_grade_level, 0)
```

### See Also

* module [aspose.words](../../)
* class [Document](../)

