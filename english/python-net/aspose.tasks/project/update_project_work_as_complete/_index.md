---
title: update_project_work_as_complete method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1280
url: /python-net/aspose.tasks/project/update_project_work_as_complete/
---

<a id="member-update_project_work_as_complete"></a>

## update\_project\_work\_as\_complete(complete\_through, set\_zero\_or\_hundred\_percent\_complete\_only) {#member-update_project_work_as_complete-dab4660f24dcb1d7c56a}

Updates all work as complete through a specified date for the entire project.

```python
def update_project_work_as_complete(self, complete_through: datetime.datetime, set_zero_or_hundred_percent_complete_only: bool, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`complete_through`|`datetime.datetime`|The date to update work as completed through.|
|`set_zero_or_hundred_percent_complete_only`|`bool`|If set to `True` updates only those tasks as 100% complete whose finish date is before specified complete-through date. Otherwise, calculates a percentage complete value based on scheduled start and complete-through dates.|

## update\_project\_work\_as\_complete(complete\_through, set\_zero\_or\_hundred\_percent\_complete\_only, task\_collection) {#member-update_project_work_as_complete-ed3e5120ab3f0b0b2c39}

Updates all work as complete through a specified date for the specified list of tasks.

```python
def update_project_work_as_complete(self, complete_through: datetime.datetime, set_zero_or_hundred_percent_complete_only: bool, task_collection: typing.Sequence[aspose.tasks.Task], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`complete_through`|`datetime.datetime`|The date to update work as completed through.|
|`set_zero_or_hundred_percent_complete_only`|`bool`|If set to `True` updates only those tasks as 100% complete whose finish date is before specified complete-through date. Otherwise, calculates a percentage complete value based on scheduled start and complete-through dates.|
|`task_collection`|`typing.Sequence[`[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)`]`|List&lt;Task&gt; of tasks to update work for.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

