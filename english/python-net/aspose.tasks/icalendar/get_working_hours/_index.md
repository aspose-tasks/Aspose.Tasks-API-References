---
title: get_working_hours method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 70
url: /python-net/aspose.tasks/icalendar/get_working_hours/
---

<a id="member-get_working_hours"></a>

## get\_working\_hours(dt) {#member-get_working_hours-780a8fffe7c4d580e496}

Returns the amount of working hours at the specified date.

```python
def get_working_hours(self, dt: datetime.datetime, /) -> datetime.timedelta:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`dt`|`datetime.datetime`|The date to get working hours for.|

### Returns

Working hours at the specified date.

## get\_working\_hours(start, finish) {#member-get_working_hours-9af39104d310d65f79be}

Returns WorkUnit - Start, Finish and Duration of working hours for the specified date time interval.

```python
def get_working_hours(self, start: datetime.datetime, finish: datetime.datetime, /) -> aspose.tasks.WorkUnit:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`start`|`datetime.datetime`|Start date of the interval.|
|`finish`|`datetime.datetime`|Finish date of the interval.|

### Returns

Instance of [WorkUnit](/tasks/python-net/aspose.tasks/workunit/) class containing Start, Finish and Duration of working hours.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ICalendar](/tasks/python-net/aspose.tasks/icalendar/)

