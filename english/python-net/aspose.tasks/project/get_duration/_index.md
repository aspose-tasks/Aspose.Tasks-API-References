---
title: get_duration method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1110
url: /python-net/aspose.tasks/project/get_duration/
---

<a id="member-get_duration"></a>

## get\_duration(val) {#member-get_duration-a3111ada5276defc8f82}

Gets [Duration](/tasks/python-net/aspose.tasks/duration/) object with the specified number of units and default duration format which is defined in project's settings [aspose.tasks.Prj.DURATION\_FORMAT](/tasks/python-net/aspose.tasks/prj/duration_format/#member-DURATION_FORMAT-df4692a6b05dd7d3cb56).

```python
def get_duration(self, val: float, /) -> aspose.tasks.Duration:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`val`|`float`|specified number of units.|

### Returns

Duration object.

### Remarks

This method should be used carefully because it returns different durations depending on Project.DurationFormat setting. For example, GetWork(1.0) will return 1 hour when Project.DurationFormat is TimeUnitType.Hour or 1 day if Project.DurationFormat is TimeUnitType.Day.

## get\_duration(val, time\_unit) {#member-get_duration-846b818daf5083c1bbb2}

Gets [Duration](/tasks/python-net/aspose.tasks/duration/) object with the specified number of [TimeUnitType](/tasks/python-net/aspose.tasks/timeunittype/) units.

```python
def get_duration(self, val: float, time_unit: aspose.tasks.TimeUnitType, /) -> aspose.tasks.Duration:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`val`|`float`|specified number of units.|
|`time_unit`|[`aspose.tasks.TimeUnitType`](/tasks/python-net/aspose.tasks/timeunittype/)|specified TimeUnitType value.|

### Returns

Duration object.

## get\_duration(time\_span, time\_unit) {#member-get_duration-7981164e6b3f58b68309}

Gets [Duration](/tasks/python-net/aspose.tasks/duration/) object with the specified System.TimeSpan value and specified [TimeUnitType](/tasks/python-net/aspose.tasks/timeunittype/) value.

```python
def get_duration(self, time_span: datetime.timedelta, time_unit: aspose.tasks.TimeUnitType, /) -> aspose.tasks.Duration:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`time_span`|`datetime.timedelta`|specified System.TimeSpan value.|
|`time_unit`|[`aspose.tasks.TimeUnitType`](/tasks/python-net/aspose.tasks/timeunittype/)|specified TimeUnitType value.|

### Returns

Duration object.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

