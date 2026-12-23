---
title: set_material_resource_units method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 770
url: /python-net/aspose.tasks/resourceassignment/set_material_resource_units/
---

<a id="member-set_material_resource_units"></a>

## ResourceAssignment.set\_material\_resource\_units method {#member-set_material_resource_units-336527d2bcd1bfc560d5}

Sets units for assignment of a material resource with variable material consumption. The variable material consumption means that as the assignment duration changes, the quantity of materials used changes proportionally.

```python
def set_material_resource_units(self, arg0: float, arg1: aspose.tasks.RateScaleType) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`arg0`|`float`|Number of units accrued at the time period.|
|`arg1`|[`aspose.tasks.RateScaleType`](/tasks/python-net/aspose.tasks/ratescaletype/)|Time period at which the unit value is accrued.|

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If the method is called for assignment of non-material resource.|

### Remarks

For example, to set '123/month', SetUnitsScaled(123D, RateScaleType.Month) should be called.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ResourceAssignment](/tasks/python-net/aspose.tasks/resourceassignment/)

