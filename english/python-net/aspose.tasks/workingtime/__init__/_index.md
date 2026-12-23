---
title: WorkingTime constructor
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.tasks/workingtime/__init__/
---

<a id="member-__init__"></a>

## WorkingTime(from\_time: datetime.datetime, to\_time: datetime.datetime, /) -&gt; None {#member-__init__-c8d22c80ae5752bbcd76}

Initializes a new instance of the [WorkingTime](/tasks/python-net/aspose.tasks/workingtime/) class with a interval with the specified start and finish times.

```python
def __init__(self, from_time: datetime.datetime, to_time: datetime.datetime, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`from_time`|`datetime.datetime`|interval start time|
|`to_time`|`datetime.datetime`|interval end time|

## WorkingTime(from\_hours, to\_hours) {#member-__init__-9534c3098bff75ecfeb1}

Initializes a new instance of the [WorkingTime](/tasks/python-net/aspose.tasks/workingtime/) class with an interval item with the specified start and finish times.

```python
def __init__(self, from_hours: int, to_hours: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`from_hours`|`int`|Interval's start time represented by whole number of hours (0-24).|
|`to_hours`|`int`|Interval's end time represented by whole number of hours (0-24).|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|When toTime less than of equal to toTime argument or when interval between fromTime and toTime is greater than 24 hours.|

## WorkingTime(from\_time: datetime.timedelta, to\_time: datetime.timedelta, /) -&gt; None {#member-__init__-b09f9f8197bf75f5de0f}

Initializes a new instance of the [WorkingTime](/tasks/python-net/aspose.tasks/workingtime/) class with an interval item with the specified start and finish times.

```python
def __init__(self, from_time: datetime.timedelta, to_time: datetime.timedelta, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`from_time`|`datetime.timedelta`|Interval's start time represented by System.TimeSpan struct.|
|`to_time`|`datetime.timedelta`|Interval's end time represented by System.TimeSpan struct.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|When toTime less than of equal to toTime argument or when interval between fromTime and toTime is greater than 24 hours.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [WorkingTime](/tasks/python-net/aspose.tasks/workingtime/)

