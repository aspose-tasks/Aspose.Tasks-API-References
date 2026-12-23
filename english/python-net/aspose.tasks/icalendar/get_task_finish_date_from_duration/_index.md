---
title: get_task_finish_date_from_duration method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.tasks/icalendar/get_task_finish_date_from_duration/
---

<a id="member-get_task_finish_date_from_duration"></a>

## ICalendar.get\_task\_finish\_date\_from\_duration method {#member-get_task_finish_date_from_duration-e071037446b8edd078af}

Calculates the task finish date and time from its start date, split parts and the work duration.

```python
def get_task_finish_date_from_duration(self, task: aspose.tasks.Task, duration: datetime.timedelta, /) -> datetime.datetime:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`task`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|The task to calculate finish date for.|
|`duration`|`datetime.timedelta`|The duration to calculate.|

### Returns

Task's finish date for the given start date and duration.

### Remarks

Returns DateTime.MinValue if task is summary, `None` or its start date is not set.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ICalendar](/tasks/python-net/aspose.tasks/icalendar/)

