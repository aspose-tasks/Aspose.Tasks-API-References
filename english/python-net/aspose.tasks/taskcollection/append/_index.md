---
title: append method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 150
url: /python-net/aspose.tasks/taskcollection/append/
---

<a id="member-append"></a>

## TaskCollection.append method {#member-append-d5796f776f81340c0a4c}

Add the specified task to the instance of the [TaskCollection](/tasks/python-net/aspose.tasks/taskcollection/) class. If ParentProject.CalculationMode is None user should invoke Project.Recalculate() after using this method (It will reschedule all project tasks (start/finish dates, sets early/late dates) and calculate the dependent fields such as slacks, work and cost fields, ids and outline levels). If ParentProject.CalculationMode is Manual the method will calculate only task id, outline level and outline numbers automatically. If ParentProject.CalculationMode is Automatic the method reschedules all project's tasks automatically (start/finish dates, sets early/late dates, calculates slacks, work and cost fields, recalculates ids and outline levels).

```python
def append(self, value: aspose.tasks.Task) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`value`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|the specified task which should be added to this task collection.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TaskCollection](/tasks/python-net/aspose.tasks/taskcollection/)

