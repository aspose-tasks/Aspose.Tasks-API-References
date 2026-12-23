---
title: create_cost_timephased method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.tasks/timephaseddata/create_cost_timephased/
---

<a id="member-create_cost_timephased"></a>

## create\_cost\_timephased(uid, start, finish, value, time\_unit, type) {#member-create_cost_timephased-73d5eda17931c39968d5}

Creates and initializes a new instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for cost-based time phased data.

```python
@staticmethod
def create_cost_timephased(uid: int, start: datetime.datetime, finish: datetime.datetime, value: float, time_unit: aspose.tasks.TimeUnitType, type: aspose.tasks.TimephasedDataType, /) -> aspose.tasks.TimephasedData:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`uid`|`int`|UID of the task.|
|`start`|`datetime.datetime`|start date-time.|
|`finish`|`datetime.datetime`|Finish date-time.|
|`value`|`float`|Cost value.|
|`time_unit`|[`aspose.tasks.TimeUnitType`](/tasks/python-net/aspose.tasks/timeunittype/)|Time unit type.|
|`type`|[`aspose.tasks.TimephasedDataType`](/tasks/python-net/aspose.tasks/timephaseddatatype/)|Time-phased data type.|

### Returns

A instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for cost-based time phased data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If negative cost value was specified.|

## create\_cost\_timephased(uid, start, finish, value, type) {#member-create_cost_timephased-cc5eacf768c75356c7d8}

Creates and initializes a new instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for cost-based time phased data.

```python
@staticmethod
def create_cost_timephased(uid: int, start: datetime.datetime, finish: datetime.datetime, value: float, type: aspose.tasks.TimephasedDataType, /) -> aspose.tasks.TimephasedData:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`uid`|`int`|UID of the task.|
|`start`|`datetime.datetime`|start date-time.|
|`finish`|`datetime.datetime`|Finish date-time.|
|`value`|`float`|Cost value.|
|`type`|[`aspose.tasks.TimephasedDataType`](/tasks/python-net/aspose.tasks/timephaseddatatype/)|Time-phased data type.|

### Returns

A instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for cost-based time phased data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If negative cost value was specified.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/)

