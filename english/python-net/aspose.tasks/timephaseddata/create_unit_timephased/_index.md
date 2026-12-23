---
title: create_unit_timephased method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 130
url: /python-net/aspose.tasks/timephaseddata/create_unit_timephased/
---

<a id="member-create_unit_timephased"></a>

## TimephasedData.create\_unit\_timephased method {#member-create_unit_timephased-092ed55a8b9c9320bbfa}

Creates and initializes a new instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for unit-based time phased data of an assignment of a material resource.

```python
@staticmethod
def create_unit_timephased(arg0: int, arg1: datetime.datetime, arg2: datetime.datetime, arg3: float, arg4: aspose.tasks.TimephasedDataType) -> aspose.tasks.TimephasedData:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`int`|UID of the task.|
|`arg1`|`datetime.datetime`|Start date-time.|
|`arg2`|`datetime.datetime`|Finish date-time.|
|`arg3`|`float`|Number of units.|
|`arg4`|[`aspose.tasks.TimephasedDataType`](/tasks/python-net/aspose.tasks/timephaseddatatype/)|Time-phased data type.|

### Returns

A instance of the [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class for cost-based time phased data.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If negative amount of units was specified.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/)

