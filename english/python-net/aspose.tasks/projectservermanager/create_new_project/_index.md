---
title: create_new_project method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 20
url: /python-net/aspose.tasks/projectservermanager/create_new_project/
---

<a id="member-create_new_project"></a>

## create\_new\_project(project) {#member-create_new_project-0e7de63b0af506bfca7b}

Creates new project in Project Server\\Project Online instance using default save options.

```python
def create_new_project(self, project: aspose.tasks.Project, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project`|[`aspose.tasks.Project`](/tasks/python-net/aspose.tasks/project/)|The project to save to Project Server\\Project Online instance.|

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.tasks.ProjectOnlineException`](/tasks/python-net/aspose.tasks/projectonlineexception/)|In case of communication error or error returned by a server.|

## create\_new\_project(project, save\_options) {#member-create_new_project-04dbef03bf10cdbfea12}

Creates new project in Project Server\\Project Online instance using the specified save options.

```python
def create_new_project(self, project: aspose.tasks.Project, save_options: aspose.tasks.ProjectServerSaveOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project`|[`aspose.tasks.Project`](/tasks/python-net/aspose.tasks/project/)|The project to save to Project Server\\Project Online instance.|
|`save_options`|[`aspose.tasks.ProjectServerSaveOptions`](/tasks/python-net/aspose.tasks/projectserversaveoptions/)|Instance of [ProjectServerSaveOptions](/tasks/python-net/aspose.tasks/projectserversaveoptions/) class.|

### Exceptions
| Exception | Description |
| :- | :- |
|[`aspose.tasks.ProjectOnlineException`](/tasks/python-net/aspose.tasks/projectonlineexception/)|In case of communication error or error returned by a server.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ProjectServerManager](/tasks/python-net/aspose.tasks/projectservermanager/)

