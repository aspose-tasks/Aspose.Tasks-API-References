---
title: set_baseline method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1260
url: /python-net/aspose.tasks/project/set_baseline/
---

<a id="member-set_baseline"></a>

## set\_baseline(baseline\_type) {#member-set_baseline-d3875f75755e2598a953}

Saves baseline fields to the specified baseline for the entire project.

```python
def set_baseline(self, baseline_type: aspose.tasks.BaselineType, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`baseline_type`|[`aspose.tasks.BaselineType`](/tasks/python-net/aspose.tasks/baselinetype/)|The baseline type to save baseline data to.|

## set\_baseline(baseline\_type, task\_collection) {#member-set_baseline-b309388d230e440b34de}

Saves baseline fields to the specified baseline for the selected tasks.

```python
def set_baseline(self, baseline_type: aspose.tasks.BaselineType, task_collection: typing.Iterable[aspose.tasks.Task], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`baseline_type`|[`aspose.tasks.BaselineType`](/tasks/python-net/aspose.tasks/baselinetype/)|The baseline type to save baseline data to.|
|`task_collection`|`typing.Iterable[`[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)`]`|List of tasks to save baseline data for.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

