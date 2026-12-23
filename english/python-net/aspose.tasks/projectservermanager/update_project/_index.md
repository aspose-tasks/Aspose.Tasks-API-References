---
title: update_project method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 60
url: /python-net/aspose.tasks/projectservermanager/update_project/
---

<a id="member-update_project"></a>

## update\_project(project) {#member-update_project-943de34445dceff13c11}

Updates existing project in Project Server\\Project Online instance using default save options. The existing project will be overwritten.

```python
def update_project(self, project: aspose.tasks.Project, /) -> None:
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

### Remarks

Project's property 'project.Get(Prj.Guid)' should be a valid guid of a project which exists in Project Server account \\ Project Online instance.

## update\_project(project, save\_options) {#member-update_project-ec8388a3d41fc809b66c}

Updates existing project in Project Server\\Project Online instance using the specified save options. The existing project will be overwritten.

```python
def update_project(self, project: aspose.tasks.Project, save_options: aspose.tasks.ProjectServerSaveOptions, /) -> None:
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

### Remarks

saveOptions.ProjectGuid should be set to a guid of a project which exists on Project Server\\ Project Online instance.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ProjectServerManager](/tasks/python-net/aspose.tasks/projectservermanager/)

