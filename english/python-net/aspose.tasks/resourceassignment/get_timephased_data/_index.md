---
title: get_timephased_data method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 740
url: /python-net/aspose.tasks/resourceassignment/get_timephased_data/
---

<a id="member-get_timephased_data"></a>

## get\_timephased\_data(start, end) {#member-get_timephased_data-8f6320084e18ccf621ef}

Returns [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) object with the instances of [aspose.tasks.ResourceAssignment.timephased\_data](/tasks/python-net/aspose.tasks/resourceassignment/timephased_data/#member-timephased_data-db08d6408ccfa2533340) class within given start and end dates of [aspose.tasks.TimephasedDataType.ASSIGNMENT\_WORK](/tasks/python-net/aspose.tasks/timephaseddatatype/#member-ASSIGNMENT_WORK).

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

returns a list containing instances of [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class.

## get\_timephased\_data(start, end, timephased\_type) {#member-get_timephased_data-58454e5cd4f97de6db02}

Returns the instance [TimephasedDataCollection](/tasks/python-net/aspose.tasks/timephaseddatacollection/) class containing instances of [aspose.tasks.ResourceAssignment.timephased\_data](/tasks/python-net/aspose.tasks/resourceassignment/timephased_data/#member-timephased_data-db08d6408ccfa2533340) class within given start and end dates of specified [TimephasedDataType](/tasks/python-net/aspose.tasks/timephaseddatatype/).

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

returns a list which contains instances of [TimephasedData](/tasks/python-net/aspose.tasks/timephaseddata/) class.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ResourceAssignment](/tasks/python-net/aspose.tasks/resourceassignment/)

