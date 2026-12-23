---
title: create_resource_definition method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 310
url: /python-net/aspose.tasks/extendedattributedefinition/create_resource_definition/
---

<a id="member-create_resource_definition"></a>

## create\_resource\_definition(custom\_field\_type, field\_id, alias) {#member-create_resource_definition-e6b06c693a376b5f1340}

Factory method which creates a simple extended attribute definition, which Microsoft Project shows as "None". It has [aspose.tasks.ExtendedAttributeDefinition.calculation\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/calculation_type/#member-calculation_type-8846a329aa81214eddf0) equals to [aspose.tasks.CalculationType.NONE](/tasks/python-net/aspose.tasks/calculationtype/#member-NONE) and can be used in Resource only. You are required to specify `custom_field_type`, `field_id` and `alias` when call this method.

```python
@staticmethod
def create_resource_definition(custom_field_type: aspose.tasks.CustomFieldType, field_id: aspose.tasks.ExtendedAttributeResource, alias: str, /) -> aspose.tasks.ExtendedAttributeDefinition:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`custom_field_type`|[`aspose.tasks.CustomFieldType`](/tasks/python-net/aspose.tasks/customfieldtype/)|The specified [CustomFieldType](/tasks/python-net/aspose.tasks/customfieldtype/) type.|
|`field_id`|[`aspose.tasks.ExtendedAttributeResource`](/tasks/python-net/aspose.tasks/extendedattributeresource/)|The specified [ExtendedAttributeResource](/tasks/python-net/aspose.tasks/extendedattributeresource/) field ID.|
|`alias`|`str`|The specified System.String alias.|

### Returns

Created instance of the [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/) class with specified `custom_field_type`, `field_id` and `alias`.

## create\_resource\_definition(field\_id, alias) {#member-create_resource_definition-972bbe982c76ed0f1a8b}

Factory method which creates a simple extended attribute definition, which Microsoft Project shows as "None". It has [aspose.tasks.ExtendedAttributeDefinition.calculation\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/calculation_type/#member-calculation_type-8846a329aa81214eddf0) equals to [aspose.tasks.CalculationType.NONE](/tasks/python-net/aspose.tasks/calculationtype/#member-NONE) and can be used in Resource only. You are required to specify `field_id` and `alias` when call this method. The field type is inferred from field id.

```python
@staticmethod
def create_resource_definition(field_id: aspose.tasks.ExtendedAttributeResource, alias: str, /) -> aspose.tasks.ExtendedAttributeDefinition:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`field_id`|[`aspose.tasks.ExtendedAttributeResource`](/tasks/python-net/aspose.tasks/extendedattributeresource/)|The specified [ExtendedAttributeResource](/tasks/python-net/aspose.tasks/extendedattributeresource/) field ID.|
|`alias`|`str`|The specified System.String alias.|

### Returns

Created instance of the [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/) class with specified `field_id` and `alias`.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/)

