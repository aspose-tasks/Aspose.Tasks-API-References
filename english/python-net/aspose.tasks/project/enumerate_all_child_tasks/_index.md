---
title: enumerate_all_child_tasks method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1090
url: /python-net/aspose.tasks/project/enumerate_all_child_tasks/
---

<a id="member-enumerate_all_child_tasks"></a>

## Project.enumerate\_all\_child\_tasks method {#member-enumerate_all_child_tasks-84a230b893cb60d50a71}

Recursively enumerates all project's tasks including root task.

```python
def enumerate_all_child_tasks(self) -> typing.Iterable[aspose.tasks.Task]:
    ...
```

### Returns

IEnumerable which can be used to iterate over all project's tasks.

### Remarks

Provides a more lightweight way to iterate over tasks compared to [aspose.tasks.Project.select\_all\_child\_tasks](/tasks/python-net/aspose.tasks/project/select_all_child_tasks/#member-select_all_child_tasks-b9cf171932b209347067) method as it does not allocate memory for all tasks.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

