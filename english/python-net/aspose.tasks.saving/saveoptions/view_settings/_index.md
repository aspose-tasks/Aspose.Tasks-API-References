---
title: view_settings property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 240
url: /python-net/aspose.tasks.saving/saveoptions/view_settings/
---

<a id="member-view_settings"></a>

## SaveOptions.view\_settings property {#member-view_settings-b6fdf91d6393b9726627}

Gets or sets a view ([aspose.tasks.saving.SaveOptions.view](/tasks/python-net/aspose.tasks.saving/saveoptions/view/#member-view-f0a4f3a3de435832bc7b)) to render. You can use this options to explicitly specify which view should be saved to PDF, HTML or Image formats. If this property is set, [PresentationFormat](/tasks/python-net/aspose.tasks.visualization/presentationformat/) property is ignored when project is saved. View should be from one of the following screen (([aspose.tasks.View.screen](/tasks/python-net/aspose.tasks/view/screen/#member-screen-7c8d93f5e5223e74e717))): (Gantt, TaskSheet, TaskUsage, ResourceSheet, ResourceUsage)

```python
@property
def view_settings(self) -> aspose.tasks.View:
    ...

@view_settings.setter
def view_settings(self, value: aspose.tasks.View) -> None:
    ...
```

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|When set method is called and instance of View class with not supported value of Screen property is provided.|

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [SaveOptions](/tasks/python-net/aspose.tasks.saving/saveoptions/)

