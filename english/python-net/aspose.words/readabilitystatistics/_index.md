---
title: ReadabilityStatistics class
linktitle: ReadabilityStatistics class
articleTitle: ReadabilityStatistics class
second_title: Aspose.Words for Python
description: "aspose.words.ReadabilityStatistics class. Provides information about document readability score."
type: docs
weight: 20800
url: /python-net/aspose.words/readabilitystatistics/
---

## ReadabilityStatistics class

Provides information about document readability score.


### Properties

| Name | Description |
| --- | --- |
| [flesch_kincaid_grade_level](./flesch_kincaid_grade_level/) | Flesch-Kincaid Grade Level score. |
| [flesch_reading_easy](./flesch_reading_easy/) | Flesch Reading Easy score. |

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

* module [aspose.words](../)

