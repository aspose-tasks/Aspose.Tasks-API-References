---
title: TaskCollection
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1300
url: /python-net/aspose.tasks/taskcollection/
---

## TaskCollection class

Represents a collection of [Task](/tasks/python-net/aspose.tasks/task/) objects.

**Protocols:** `typing.MutableSequence[aspose.tasks.Task]`

## Indexers
| Name | Description |
| :- | :- |
|<a id="member-__getitem__"></a><a id="member-__getitem__-128aecc5531b49b8f2a4"></a>[`__getitem__(index)`](/tasks/python-net/aspose.tasks/taskcollection/__getitem__/)|Returns the element at the specified index.|
|<a id="member-__setitem__"></a><a id="member-__setitem__-d384ed691a7af01f5f35"></a>[`__setitem__(index, value)`](/tasks/python-net/aspose.tasks/taskcollection/__setitem__/)|Returns the element at the specified index.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-length"></a><a id="member-length-197818f9d3b6fe064688"></a>[`length`](/tasks/python-net/aspose.tasks/taskcollection/length/)|Gets the number of objects contained in the TaskCollection.|
|<a id="member-parent_project"></a><a id="member-parent_project-9a0bffdf110e507cda38"></a>[`parent_project`](/tasks/python-net/aspose.tasks/taskcollection/parent_project/)|Gets the parent project of the TaskCollection object.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__add__"></a><a id="member-__add__-75ae66573e7a1983c7f5"></a>[`__add__(other)`](/tasks/python-net/aspose.tasks/taskcollection/__add__/)|Returns a list containing the items followed by the items from the other iterable.|
|<a id="member-__contains__"></a><a id="member-__contains__-46f07e36b1d53286d24e"></a>[`__contains__(value)`](/tasks/python-net/aspose.tasks/taskcollection/__contains__/)|Checks if collection contains specified item.|
|<a id="member-__delitem__"></a><a id="member-__delitem__-185cc8c01f6b9782e67f"></a>[`__delitem__(index)`](/tasks/python-net/aspose.tasks/taskcollection/__delitem__/)| |
|<a id="member-__iadd__"></a><a id="member-__iadd__-0da0578d278d7bf9ccb4"></a>[`__iadd__(other)`](/tasks/python-net/aspose.tasks/taskcollection/__iadd__/)|Extends the sequence with the items from the other iterable.|
|<a id="member-__imul__"></a><a id="member-__imul__-e61080fada2664124697"></a>[`__imul__(count)`](/tasks/python-net/aspose.tasks/taskcollection/__imul__/)|Repeats the sequence in place the specified number of times.|
|<a id="member-__iter__"></a><a id="member-__iter__-eae0edc349f02036b60f"></a>[`__iter__()`](/tasks/python-net/aspose.tasks/taskcollection/__iter__/)|Returns an enumerator for this collection.|
|<a id="member-__len__"></a><a id="member-__len__-86397bfdf20d3402b067"></a>[`__len__()`](/tasks/python-net/aspose.tasks/taskcollection/__len__/)|Gets the number of objects contained in the TaskCollection.|
|<a id="member-__mul__"></a><a id="member-__mul__-4448dfe0510ad986290e"></a>[`__mul__(count)`](/tasks/python-net/aspose.tasks/taskcollection/__mul__/)|Returns a list containing the sequence repeated the specified number of times.|
|<a id="member-__rmul__"></a><a id="member-__rmul__-acf762eeb41fa68a0be7"></a>[`__rmul__(count)`](/tasks/python-net/aspose.tasks/taskcollection/__rmul__/)|Returns a list containing the sequence repeated the specified number of times.|
|<a id="member-add"></a><a id="member-add-3b6da81cf06df30d1d20"></a>[`add()`](/tasks/python-net/aspose.tasks/taskcollection/add/#member-add-3b6da81cf06df30d1d20)|Adds new task to project tasks collection on the same outline level of the last task.|
|<a id="member-add-a8b5b17823b44508c264"></a>[`add(parameters)`](/tasks/python-net/aspose.tasks/taskcollection/add/#member-add-a8b5b17823b44508c264)|Inserts a new task before a task with the specified id and on the same outline level.|
|<a id="member-add-0d188d5ae1eb0c3714af"></a>[`add(task_name)`](/tasks/python-net/aspose.tasks/taskcollection/add/#member-add-0d188d5ae1eb0c3714af)|Adds a new task to children tasks collection.|
|<a id="member-add-d97645249bf4d75af441"></a>[`add(task_name, before_task_id)`](/tasks/python-net/aspose.tasks/taskcollection/add/#member-add-d97645249bf4d75af441)|Adds a new recurring task to children tasks collection.|
|<a id="member-append"></a><a id="member-append-d5796f776f81340c0a4c"></a>[`append(value)`](/tasks/python-net/aspose.tasks/taskcollection/append/)|Add the specified task to the instance of the [TaskCollection](/tasks/python-net/aspose.tasks/taskcollection/) class. If ParentProject.CalculationMode is None user should invoke Project.Recalculate() after using this method (It will reschedule all project tasks (start/finish dates, sets early/late dates) and calculate the dependent fields such as slacks, work and cost fields, ids and outline levels). If ParentProject.CalculationMode is Manual the method will calculate only task id, outline level and outline numbers automatically. If ParentProject.CalculationMode is Automatic the method reschedules all project's tasks automatically (start/finish dates, sets early/late dates, calculates slacks, work and cost fields, recalculates ids and outline levels).|
|<a id="member-clear"></a><a id="member-clear-25b31fab5b9792e44d14"></a>[`clear()`](/tasks/python-net/aspose.tasks/taskcollection/clear/)| |
|<a id="member-contains"></a><a id="member-contains-bcd8c3f3376f28f435d0"></a>[`contains(value)`](/tasks/python-net/aspose.tasks/taskcollection/contains/)|Checks if collection contains specified item.|
|<a id="member-copy"></a><a id="member-copy-0da5b88dd23be8b81e31"></a>[`copy()`](/tasks/python-net/aspose.tasks/taskcollection/copy/)| |
|<a id="member-count"></a><a id="member-count-2b3a182f68ceb177600f"></a>[`count(value)`](/tasks/python-net/aspose.tasks/taskcollection/count/)| |
|<a id="member-extend"></a><a id="member-extend-34e0bc6bf9ba5151f931"></a>[`extend(values)`](/tasks/python-net/aspose.tasks/taskcollection/extend/)| |
|<a id="member-get_by_id"></a><a id="member-get_by_id-1e68734e140a7578a999"></a>[`get_by_id(arg0)`](/tasks/python-net/aspose.tasks/taskcollection/get_by_id/)|Returns a task with the specified Id whose ancestor is parent task of this collection .|
|<a id="member-get_by_uid"></a><a id="member-get_by_uid-481997ed0c7416afd6f7"></a>[`get_by_uid(arg0)`](/tasks/python-net/aspose.tasks/taskcollection/get_by_uid/)|Returns a task with the specified Uid whose ancestor is parent task of this collection .|
|<a id="member-index"></a><a id="member-index-3dba7695f4d8e938ce3d"></a>[`index(value)`](/tasks/python-net/aspose.tasks/taskcollection/index/)| |
|<a id="member-insert"></a><a id="member-insert-58e9f95fb64ddb8eb603"></a>[`insert(index, value)`](/tasks/python-net/aspose.tasks/taskcollection/insert/)|This is the stub implementation of IList's Insert method, that only throws NotSupportedException|
|<a id="member-pop"></a><a id="member-pop-e72dbc18e79dd161ba0c"></a>[`pop()`](/tasks/python-net/aspose.tasks/taskcollection/pop/#member-pop-e72dbc18e79dd161ba0c)| |
|<a id="member-pop-1027e6fadff96f98e78a"></a>[`pop(index)`](/tasks/python-net/aspose.tasks/taskcollection/pop/#member-pop-1027e6fadff96f98e78a)| |
|<a id="member-remove"></a><a id="member-remove-e0cdc7eb50fa3cc732d0"></a>[`remove(value)`](/tasks/python-net/aspose.tasks/taskcollection/remove/)|This is the stub implementation of ICollection's Remove method, that only throws NotSupportedException|
|<a id="member-reverse"></a><a id="member-reverse-bf88037a28bfb3be2bd8"></a>[`reverse()`](/tasks/python-net/aspose.tasks/taskcollection/reverse/)| |
|<a id="member-sort"></a><a id="member-sort-96a3b10a7b1deb3ebbf6"></a>[`sort(key, reverse)`](/tasks/python-net/aspose.tasks/taskcollection/sort/)| |
|<a id="member-to_list"></a><a id="member-to_list-eee7b3b900b91eb681a5"></a>[`to_list()`](/tasks/python-net/aspose.tasks/taskcollection/to_list/)|Converts the TaskCollection object to a list of [Task](/tasks/python-net/aspose.tasks/task/) objects.|

### See Also

* namespace [aspose.tasks](/tasks/python-net/aspose.tasks/)
* assembly [Aspose.Tasks](/tasks/python-net/)

