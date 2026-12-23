---
title: select_between_start_and_finish method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 250
url: /python-net/aspose.tasks/timephaseddatacollection/select_between_start_and_finish/
---

<a id="member-select_between_start_and_finish"></a>

## TimephasedDataCollection.select\_between\_start\_and\_finish method {#member-select_between_start_and_finish-3bbbbdb9d0a999e4ba30}

Selects all time phases between `arg1` and `arg2`. Has O(log n) complexity in average case.

```python
def select_between_start_and_finish(self, arg0: aspose.tasks.TimephasedDataType, arg1: datetime.datetime, arg2: datetime.datetime) -> typing.MutableSequence[aspose.tasks.TimephasedData]:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|[`aspose.tasks.TimephasedDataType`](/tasks/python-net/aspose.tasks/timephaseddatatype/)|Type of time phases to select.|
|`arg1`|`datetime.datetime`|Interval's start.|
|`arg2`|`datetime.datetime`|Interval's finish.|

### Returns

Returns new list instance of [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) data ordered by Start property.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/)

