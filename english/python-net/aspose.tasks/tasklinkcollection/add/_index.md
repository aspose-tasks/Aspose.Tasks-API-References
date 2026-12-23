---
title: add method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 140
url: /python-net/aspose.tasks/tasklinkcollection/add/
---

<a id="member-add"></a>

## add(pred, succ) {#member-add-5dec5f4d771e302b6afc}

Returns an instance of Finish-Start [TaskLink](/tasks/python-net/aspose.tasks/tasklink/) which has been added to the TaskLinkCollection object.

```python
def add(self, pred: aspose.tasks.Task, succ: aspose.tasks.Task, /) -> aspose.tasks.TaskLink:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`pred`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Predecessor task.|
|`succ`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Successor task.|

### Returns

a task link instance which has been added to this object.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If any of input tasks is equal to `None` then ValueError will be thrown.|

## add(pred, succ, link\_type) {#member-add-79b18ebe17aab8efd372}

Returns an instance of [TaskLink](/tasks/python-net/aspose.tasks/tasklink/) which has been added to the TaskLinkCollection object.

```python
def add(self, pred: aspose.tasks.Task, succ: aspose.tasks.Task, link_type: aspose.tasks.TaskLinkType, /) -> aspose.tasks.TaskLink:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`pred`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Predecessor task.|
|`succ`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Successor task.|
|`link_type`|[`aspose.tasks.TaskLinkType`](/tasks/python-net/aspose.tasks/tasklinktype/)|Link type [TaskLinkType](/tasks/python-net/aspose.tasks/tasklinktype/)|

### Returns

a task link instance which has been added to this object.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If any of input tasks is equal to `None` then ValueError will be thrown.|

## add(pred, succ, link\_type, lag) {#member-add-1b143939c6046ec3be81}

Returns an instance of [TaskLink](/tasks/python-net/aspose.tasks/tasklink/) which has been added to the TaskLinkCollection object.

```python
def add(self, pred: aspose.tasks.Task, succ: aspose.tasks.Task, link_type: aspose.tasks.TaskLinkType, lag: aspose.tasks.Duration, /) -> aspose.tasks.TaskLink:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`pred`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Predecessor task.|
|`succ`|[`aspose.tasks.Task`](/tasks/python-net/aspose.tasks/task/)|Successor task.|
|`link_type`|[`aspose.tasks.TaskLinkType`](/tasks/python-net/aspose.tasks/tasklinktype/)|Link type [TaskLinkType](/tasks/python-net/aspose.tasks/tasklinktype/)|
|`lag`|[`aspose.tasks.Duration`](/tasks/python-net/aspose.tasks/duration/)|Link lag [Duration](/tasks/python-net/aspose.tasks/duration/).|

### Returns

a task link which has been added to this object.

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|If any of input tasks is equal to `None` then ValueError will be thrown.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TaskLinkCollection](/tasks/python-net/aspose.tasks/tasklinkcollection/)

