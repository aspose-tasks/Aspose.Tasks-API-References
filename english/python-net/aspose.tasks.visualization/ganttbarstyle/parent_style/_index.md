---
title: parent_style property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 160
url: /python-net/aspose.tasks.visualization/ganttbarstyle/parent_style/
---

<a id="member-parent_style"></a>

## GanttBarStyle.parent\_style property {#member-parent_style-99c1b20104141491d99b}

Gets or sets parent (or common) style for custom task-specific style.

```python
@property
def parent_style(self) -> aspose.tasks.visualization.GanttBarStyle:
    ...

@parent_style.setter
def parent_style(self, value: aspose.tasks.visualization.GanttBarStyle) -> None:
    ...
```

### Remarks

Task can have multiple custom styles with different parent styles. For example consider task having custom style with "Critical" parent style and another style with "Normal" parent style. Simply put, if task is critical, the first style is applied. If task becomes non-critical, the second style is applied (this logic is inherited from Microsoft Project Professional).

## See Also

* module [aspose.tasks.visualization](/tasks/python-net/aspose.tasks.visualization/)
* class [GanttBarStyle](/tasks/python-net/aspose.tasks.visualization/ganttbarstyle/)

