---
title: MPPSaveOptions
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.tasks.saving/mppsaveoptions/
---

## MPPSaveOptions class

Allows to specify additional options when saving project data to MPP.

**Inheritance:** [aspose.tasks.saving.SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/)

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-f8dcd4980f76ddae49dd"></a>[`MPPSaveOptions()`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/__init__/)|Initializes a new instance of the [MPPSaveOptions](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/) class.|
## Properties
| Name | Description |
| :- | :- |
|<a id="member-clear_vba"></a><a id="member-clear_vba-525b49f93fc56704c652"></a>[`clear_vba`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/clear_vba/)|Gets or sets a value indicating whether to remove existing VBA macros data when saving a project to MPP format.|
|<a id="member-protection_password"></a><a id="member-protection_password-73baa344db62761e9aba"></a>[`protection_password`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/protection_password/)|Gets or sets a password which is used to protect a resulting MPP file. Currently is supported for MS Project 2010 and newer formats. `None` value indicates that the project file is not protected.|
|<a id="member-remove_invalid_assignments"></a><a id="member-remove_invalid_assignments-1d8cabc14499877d26fa"></a>[`remove_invalid_assignments`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/remove_invalid_assignments/)|Gets or sets a value indicating whether to remove invalid resource assignments when saving to MPP. MS Project creates an empty resource assignment for each task. Set this flag to `True` to remove them on save.|
|[`save_format`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/save_format/)|Gets or sets the format in which the document will be saved if this save options object is used. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|[`tasks_comparer`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/tasks_comparer/)|Gets or sets the comparer to sort tasks on Gantt chart and Task Sheet chart. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|[`tasks_filter`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/tasks_filter/)|Gets or sets the condition which is used to filter tasks rendered on Gantt, Task Sheet and Task Usage charts. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|<a id="member-write_filters"></a><a id="member-write_filters-11a45b838c557746277b"></a>[`write_filters`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/write_filters/)|Gets or sets a value indicating whether to write filter data when saving a project to MPP for format. Filter data includes Project.TaskFilters and Project.ResourceFilters collections.|
|<a id="member-write_groups"></a><a id="member-write_groups-7758ecc2999a100f5077"></a>[`write_groups`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/write_groups/)|Gets or sets a value indicating whether to write groups data when saving a project to MPP for format. Group data includes Project.TaskGroups and Project.ResourceGroups collections.|
|<a id="member-write_vba"></a><a id="member-write_vba-b1c163945b0c93ec75f7"></a>[`write_vba`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/write_vba/)|Gets or sets a value indicating whether to update existing VBA macros data in MPP file. Currently writing of VbaModule.SourceCode is supported.|
|<a id="member-write_view_data"></a><a id="member-write_view_data-e1d0978795997cc524e7"></a>[`write_view_data`](/tasks/python-net/aspose.tasks.saving/mppsaveoptions/write_view_data/)|Gets or sets a value indicating whether to write view data when saving a project to MPP format. View data includes Project.Views, Filters and Tables collections.|

### See Also

* namespace [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* assembly [Aspose.Tasks](/tasks/python-net/)

