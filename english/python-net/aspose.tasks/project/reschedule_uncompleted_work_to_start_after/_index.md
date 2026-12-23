---
title: reschedule_uncompleted_work_to_start_after method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1210
url: /python-net/aspose.tasks/project/reschedule_uncompleted_work_to_start_after/
---

<a id="member-reschedule_uncompleted_work_to_start_after"></a>

## reschedule\_uncompleted\_work\_to\_start\_after(after) {#member-reschedule_uncompleted_work_to_start_after-2cfe64d066445cdf8328}

Reschedules uncompleted project work to start after a specified date.

```python
def reschedule_uncompleted_work_to_start_after(self, after: datetime.datetime, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`after`|`datetime.datetime`|The date to reschedule uncompleted work after.|

## reschedule\_uncompleted\_work\_to\_start\_after(after, task\_collection) {#member-reschedule_uncompleted_work_to_start_after-8561bb2250540a228ac2}

Reschedules uncompleted work for a specified list of tasks to start after a specified date.

```python
def reschedule_uncompleted_work_to_start_after(self, after: datetime.datetime, task_collection: typing.Sequence[aspose.tasks.Task], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`after`|`datetime.datetime`|The date to reschedule uncompleted work after.|
|`task_collection`|`typing.Sequence[`[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)`]`|List&lt;Task&gt; of tasks to reschedule uncompleted work for.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

