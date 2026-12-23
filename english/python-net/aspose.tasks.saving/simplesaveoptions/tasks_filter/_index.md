---
title: tasks_filter property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.tasks.saving/simplesaveoptions/tasks_filter/
---

<a id="member-tasks_filter"></a>

## SimpleSaveOptions.tasks\_filter property {#member-tasks_filter-507303f19ad12b456ee8}

Gets or sets the condition which is used to filter tasks rendered on Gantt, Task Sheet and Task Usage charts.

```python
@property
def tasks_filter(self) -> aspose.tasks.util.ICondition[aspose.tasks.Task]:
    ...

@tasks_filter.setter
def tasks_filter(self, value: aspose.tasks.util.ICondition[aspose.tasks.Task]) -> None:
    ...
```

### Remarks

If value is not specified the default filter is used which removes non-visible tasks -- i.e. descendant tasks of collapsed tasks.

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/)

