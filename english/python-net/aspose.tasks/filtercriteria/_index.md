---
title: FilterCriteria
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 390
url: /python-net/aspose.tasks/filtercriteria/
---

## FilterCriteria class

Defines the criteria that tasks or resources must meet to be displayed in MSP view.

## Constructors
| Name | Description |
| :- | :- |
|<a id="member-__init__"></a><a id="member-__init__-e6c2d6155e0a5d8065c4"></a>[`FilterCriteria()`](/tasks/python-net/aspose.tasks/filtercriteria/__init__/)| |
## Properties
| Name | Description |
| :- | :- |
|<a id="member-criteria_rows"></a><a id="member-criteria_rows-06058a10700cfc343d48"></a>[`criteria_rows`](/tasks/python-net/aspose.tasks/filtercriteria/criteria_rows/)|Gets the list of child [FilterCriteria](/tasks/python-net/aspose.tasks/filtercriteria/) rows. If the filter contains more than one criterion row then the effect of an And operator is that the criteria for both rows must be met for the task or resource to be displayed as a result of this filter. The effect of an Or operator is that the criteria for one or the other row must be met.|
|<a id="member-field"></a><a id="member-field-726daa294aa1f45a964c"></a>[`field`](/tasks/python-net/aspose.tasks/filtercriteria/field/)|Gets or sets a [aspose.tasks.FilterCriteria.field](/tasks/python-net/aspose.tasks/filtercriteria/field/#member-field-726daa294aa1f45a964c) to change.|
|<a id="member-operation"></a><a id="member-operation-1798cf5db11d34dfc269"></a>[`operation`](/tasks/python-net/aspose.tasks/filtercriteria/operation/)|Gets or sets the criterion established with FieldName, Test, and Value relates to other criteria in the filter.|
|<a id="member-test"></a><a id="member-test-e5f41260743f63af83f6"></a>[`test`](/tasks/python-net/aspose.tasks/filtercriteria/test/)|Gets or sets the type of comparison made between FieldName and Value that acts as selection criteria for the filter. [FilterComparisonType](/tasks/python-net/aspose.tasks/filtercomparisontype/)|
|<a id="member-values"></a><a id="member-values-bffa4994a23bdf234827"></a>[`values`](/tasks/python-net/aspose.tasks/filtercriteria/values/)|Gets the object values to compare with the value of the field specified with FieldName.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-is_field_value"></a><a id="member-is_field_value-b6327e87f7788f702aa1"></a>[`is_field_value()`](/tasks/python-net/aspose.tasks/filtercriteria/is_field_value/)|Gets whether the right-hand value of FilterCriteria is a field reference, not a constant value.|
|<a id="member-set_value_field"></a><a id="member-set_value_field-ae4cc97bada5cf3c41b1"></a>[`set_value_field(arg0)`](/tasks/python-net/aspose.tasks/filtercriteria/set_value_field/)|Sets the field whose value will be compared with the value of the field specified by FieldName.|

### See Also

* namespace [aspose.tasks](/tasks/python-net/aspose.tasks/)
* assembly [Aspose.Tasks](/tasks/python-net/)

