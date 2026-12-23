---
title: add method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.tasks/taskcollection/add/
---

<a id="member-add"></a>

## add() {#member-add-3b6da81cf06df30d1d20}

Adds new task to project tasks collection on the same outline level of the last task.

```python
def add(self) -> aspose.tasks.Task:
    ...
```

### Returns

returns the newly added instance of the [Task](/tasks/python-net/aspose.tasks/task/) class.

## add(parameters) {#member-add-a8b5b17823b44508c264}

Inserts a new task before a task with the specified id and on the same outline level.

```python
def add(self, parameters: aspose.tasks.RecurringTaskParameters, /) -> aspose.tasks.Task:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`parameters`|[`aspose.tasks.RecurringTaskParameters`](/tasks/python-net/aspose.tasks/recurringtaskparameters/)|The parameters the specified parameters for creation of recurring task.|

### Returns

returns the newly added instance of the [Task](/tasks/python-net/aspose.tasks/task/) class.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Thrown if the specified parameters are `None`.|
|`ValueError`|Thrown if the specified parameters are invalid.|

## add(task\_name) {#member-add-0d188d5ae1eb0c3714af}

Adds a new task to children tasks collection.

```python
def add(self, task_name: str, /) -> aspose.tasks.Task:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`task_name`|`str`|the specified task name.|

### Returns

returns the newly added instance of the [Task](/tasks/python-net/aspose.tasks/task/) class.

## add(task\_name, before\_task\_id) {#member-add-d97645249bf4d75af441}

Adds a new recurring task to children tasks collection.

```python
def add(self, task_name: str, before_task_id: int, /) -> aspose.tasks.Task:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`task_name`|`str`|the specified task name.|
|`before_task_id`|`int`|The specified id of a task before which a new task will be inserted.|

### Returns

returns a task which was inserted before a task with the specified id.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|ArgumentOutOfRangeException is thrown if the specified id is not a valid task id.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TaskCollection](/tasks/python-net/aspose.tasks/taskcollection/)

