---
title: get_timephased_data method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1360
url: /python-net/aspose.tasks/task/get_timephased_data/
---

<a id="member-get_timephased_data"></a>

## get\_timephased\_data(start, end) {#member-get_timephased_data-8f6320084e18ccf621ef}

Returns [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) object with [aspose.tasks.Task.timephased\_data](/tasks/python-net/aspose.tasks/task/timephased_data/#member-timephased_data-db08d6408ccfa2533340) values within given start and end dates.

```python
def get_timephased_data(self, start: datetime.datetime, end: datetime.datetime, /) -> aspose.tasks.TimephasedDataCollection:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`start`|`datetime.datetime`|The start date for the time phased data.|
|`end`|`datetime.datetime`|The end date for the time phased data.|

### Returns

List of [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) to be filled in.

## get\_timephased\_data(start, end, timephased\_type) {#member-get_timephased_data-58454e5cd4f97de6db02}

Returns [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) object with [aspose.tasks.Task.timephased\_data](/tasks/python-net/aspose.tasks/task/timephased_data/#member-timephased_data-db08d6408ccfa2533340) values within given start and end dates of specified time-phased data type.

```python
def get_timephased_data(self, start: datetime.datetime, end: datetime.datetime, timephased_type: aspose.tasks.TimephasedDataType, /) -> aspose.tasks.TimephasedDataCollection:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`start`|`datetime.datetime`|The start date for the time phased data.|
|`end`|`datetime.datetime`|The end date for the time phased data.|
|`timephased_type`|[`aspose.tasks.TimephasedDataType`](/tasks/python-net/aspose.tasks/timephaseddatatype/)|The type of time phased data ([TimephasedDataType](/tasks/python-net/aspose.tasks/timephaseddatatype/)).|

### Returns

A [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) object with [aspose.tasks.Task.timephased\_data](/tasks/python-net/aspose.tasks/task/timephased_data/#member-timephased_data-db08d6408ccfa2533340) values within given start and end dates of specified timephased data type.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Task](/tasks/python-net/aspose.tasks/task/)

