---
title: split_task method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 780
url: /python-net/aspose.tasks/resourceassignment/split_task/
---

<a id="member-split_task"></a>

## ResourceAssignment.split\_task method {#member-split_task-8dcaa78f7e70f28e2427}

Splits task into two parts.

```python
def split_task(self, arg0: datetime.datetime, arg1: datetime.datetime, arg2: aspose.tasks.Calendar) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`datetime.datetime`|The beginning of work interruption to split based on.|
|`arg1`|`datetime.datetime`|The end of work interruption to split based on.|
|`arg2`|[`aspose.tasks.Calendar`](/tasks/python-net/aspose.tasks/calendar/)|The calendar to split based on.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Throws when start date is less than the assignment start date.Throws when finish date is greater than the assignment finish date.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ResourceAssignment](/tasks/python-net/aspose.tasks/resourceassignment/)

