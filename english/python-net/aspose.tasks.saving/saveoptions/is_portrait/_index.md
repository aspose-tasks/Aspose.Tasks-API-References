---
title: is_portrait property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.tasks.saving/saveoptions/is_portrait/
---

<a id="member-is_portrait"></a>

## SaveOptions.is\_portrait property {#member-is_portrait-7e457501ba449a6221e2}

Gets or sets a value indicating whether the page orientation is portrait; returns `False` if the page orientation is landscape.

```python
@property
def is_portrait(self) -> bool:
    ...

@is_portrait.setter
def is_portrait(self, value: bool) -> None:
    ...
```

### Remarks

Is not applicable when SaveOptions.PageSize == Visualization.PageSize.DefinedInView. In this case View.PageInfo.PageSettings.IsPortrait is used instead. Is not applicable when SaveOptions.CustomPageSize is set.

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [SaveOptions](/tasks/python-net/aspose.tasks.saving/saveoptions/)

