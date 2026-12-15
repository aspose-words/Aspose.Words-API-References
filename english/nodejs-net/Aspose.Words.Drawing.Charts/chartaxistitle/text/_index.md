---
title: ChartAxisTitle.text property
linktitle: text property
articleTitle: text property
second_title: Aspose.Words for Node.js
description: "ChartAxisTitle.text property. Gets or sets the text of the axis title"
type: docs
weight: 70
url: /nodejs-net/aspose.words.drawing.charts/chartaxistitle/text/
---

## ChartAxisTitle.text property

Gets or sets the text of the axis title.
If ``null`` or empty value is specified, auto generated title will be shown.



```js
get text(): string
```

### Remarks

Use [ChartAxisTitle.show](../show/) option if you need to show the title.


### Examples

Shows how to set chart axis title.

```js
let doc = new aw.Document();
let builder = new aw.DocumentBuilder(doc);

let shape = builder.insertChart(aw.Drawing.Charts.ChartType.Column, 432, 252);

let chart = shape.chart;
let seriesColl = chart.series;
// Delete default generated series.
seriesColl.clear();

seriesColl.add("AW Series 1", [ "AW Category 1", "AW Category 2" ], [ 1, 2 ]);

let chartAxisXTitle = chart.axisX.title;
chartAxisXTitle.text = "Categories";
chartAxisXTitle.show = true;
let chartAxisYTitle = chart.axisY.title;
chartAxisYTitle.text = "Values";
chartAxisYTitle.show = true;
chartAxisYTitle.overlay = true;
chartAxisYTitle.font.size = 12;
chartAxisYTitle.font.color = "#0000FF";

doc.save(base.artifactsDir + "Charts.chartAxisTitle.docx");
doc.close();
```

### See Also

* module [Aspose.Words.Drawing.Charts](../../)
* class [ChartAxisTitle](../)

