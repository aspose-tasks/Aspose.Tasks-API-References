---
title: move_to_sibling method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1370
url: /python-net/aspose.tasks/task/move_to_sibling/
---

<a id="member-move_to_sibling"></a>

## move\_to\_sibling(before\_task) {#member-move_to_sibling-19cf51693e7da4690191}

Moves the current task at the same Outline Level before the specified task. If ParentProject.CalculationMode is None user should invoke Project.Recalculate() after using this method (It will reschedule all project tasks (start/finish dates, sets early/late dates) and calculate the dependent fields such as slacks, work and cost fields, outline levels). If ParentProject.CalculationMode is Manual the method will calculate only task id, outline level and outline numbers automatically. If ParentProject.CalculationMode is Automatic the method reschedules all project's tasks automatically (start/finish dates, sets early/late dates, calculates slacks, work and cost fields, recalculates ids and outline levels).

```python
def move_to_sibling(self, before_task: aspose.tasks.Task, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`before_task`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Task before which the current task will be inserted.|

## move\_to\_sibling(before\_task\_id) {#member-move_to_sibling-e8cde6f8220369e5e934}

Moves the current task at the same Outline Level before a task with the specified Id. If ParentProject.CalculationMode is None user should invoke Project.Recalculate() after using this method (It will reschedule all project tasks (start/finish dates, sets early/late dates) and calculate the dependent fields such as slacks, work and cost fields, outline levels). If ParentProject.CalculationMode is Manual the method will calculate only task id, outline level and outline numbers automatically. If ParentProject.CalculationMode is Automatic the method reschedules all project's tasks automatically (start/finish dates, sets early/late dates, calculates slacks, work and cost fields, recalculates ids and outline levels).

```python
def move_to_sibling(self, before_task_id: int, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`before_task_id`|`int`|Id ([aspose.tasks.Tsk.ID](/tasks/python-net/aspose.tasks/tsk/id/#member-ID-bb68b479681592f1fab5)) of a task before which the current task will be inserted.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Task](/tasks/python-net/aspose.tasks/task/)

