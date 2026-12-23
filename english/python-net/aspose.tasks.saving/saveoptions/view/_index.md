---
title: view property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 230
url: /python-net/aspose.tasks.saving/saveoptions/view/
---

<a id="member-view"></a>

## SaveOptions.view property {#member-view-f0a4f3a3de435832bc7b}

Gets or sets a list of the view columns to render ([GanttChartColumn](/tasks/python-net/aspose.tasks.visualization/ganttchartcolumn/)). If not set then task ids, task names, start and finish are rendered only. If both View and [aspose.tasks.saving.SaveOptions.view\_settings](/tasks/python-net/aspose.tasks.saving/saveoptions/view_settings/#member-view_settings-b6fdf91d6393b9726627) properties are set, columns from View overrides columns from ViewSettings.

```python
@property
def view(self) -> aspose.tasks.visualization.ProjectView:
    ...

@view.setter
def view(self, value: aspose.tasks.visualization.ProjectView) -> None:
    ...
```

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [SaveOptions](/tasks/python-net/aspose.tasks.saving/saveoptions/)

