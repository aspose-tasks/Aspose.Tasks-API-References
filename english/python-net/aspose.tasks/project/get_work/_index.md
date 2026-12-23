---
title: get_work method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1150
url: /python-net/aspose.tasks/project/get_work/
---

<a id="member-get_work"></a>

## Project.get\_work method {#member-get_work-1f6307a13d1a3d826a32}

Gets [Duration](/tasks/python-net/aspose.tasks/duration/) object with the specified System.Double value and default work format.

```python
def get_work(self, arg0: float) -> aspose.tasks.Duration:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`float`|specified double value.|

### Returns

Duration object.

### Remarks

This method should be used carefully because it returns different durations depending on Project.WorkFormat setting. For example, GetWork(1.0) will return 1 hour when Project.WorkFormat is TimeUnitType.Hour or 1 day if Project.WorkFormat is TimeUnitType.Day.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

