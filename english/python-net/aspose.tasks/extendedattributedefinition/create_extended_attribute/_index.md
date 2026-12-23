---
title: create_extended_attribute method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 280
url: /python-net/aspose.tasks/extendedattributedefinition/create_extended_attribute/
---

<a id="member-create_extended_attribute"></a>

## create\_extended\_attribute() {#member-create_extended_attribute-fd3ffa15dbc8ec5c19ca}

Creates a new extended attribute with the field ID which equals to this object's field ID value.

```python
def create_extended_attribute(self) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

## create\_extended\_attribute(duration\_value) {#member-create_extended_attribute-3ad1f0e8c51bd6305e20}

Creates a new extended attribute with the field ID which equals to this object's field ID value and the specified duration value.

```python
def create_extended_attribute(self, duration_value: aspose.tasks.Duration, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`duration_value`|[`aspose.tasks.Duration`](/tasks/python-net/aspose.tasks/duration/)|The specified duration value.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If current [aspose.tasks.ExtendedAttributeDefinition.cf\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/cf_type/#member-cf_type-902db9ca16d8aaf3daa2) is not 'Duration'|

## create\_extended\_attribute(lookup\_value) {#member-create_extended_attribute-074bd2a0132c1d12abd0}

Creates new extended attribute linked with specified [Value](/tasks/python-net/aspose.tasks/value/) item.

```python
def create_extended_attribute(self, lookup_value: aspose.tasks.Value, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`lookup_value`|[`aspose.tasks.Value`](/tasks/python-net/aspose.tasks/value/)|The specified [Value](/tasks/python-net/aspose.tasks/value/) item.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class linked with specified [Value](/tasks/python-net/aspose.tasks/value/) item.

### Remarks

`lookup_value` should be previously added to the [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/) using [aspose.tasks.ExtendedAttributeDefinition.add\_lookup\_value](/tasks/python-net/aspose.tasks/extendedattributedefinition/add_lookup_value/#member-add_lookup_value-a40f00d290ac3b83fa42) method.

## create\_extended\_attribute(flag\_value) {#member-create_extended_attribute-e40589532168174576d8}

Creates a new extended attribute with the field ID which equals to this object's field ID value and the specified flag value.

```python
def create_extended_attribute(self, flag_value: bool, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`flag_value`|`bool`|The specified flag value.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If current [aspose.tasks.ExtendedAttributeDefinition.cf\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/cf_type/#member-cf_type-902db9ca16d8aaf3daa2) is not 'Flag'|

## create\_extended\_attribute(date\_time\_value) {#member-create_extended_attribute-3e9e81221ad72d2fdfde}

Creates a new extended attribute with the field ID which equals to this object's field ID value and the specified date value.

```python
def create_extended_attribute(self, date_time_value: datetime.datetime, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`date_time_value`|`datetime.datetime`|The specified date time value.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If current [aspose.tasks.ExtendedAttributeDefinition.cf\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/cf_type/#member-cf_type-902db9ca16d8aaf3daa2) is not 'Date', 'Start' or 'Finish'|

## create\_extended\_attribute(numeric\_value) {#member-create_extended_attribute-5530b1a611553c4b6763}

Creates a new extended attribute with the field ID which equals to this object's field ID value and the specified numeric value.

```python
def create_extended_attribute(self, numeric_value: decimal.Decimal, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`numeric_value`|`decimal.Decimal`|The specified numeric value.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If current [aspose.tasks.ExtendedAttributeDefinition.cf\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/cf_type/#member-cf_type-902db9ca16d8aaf3daa2) is not 'Number' or 'Cost'|

## create\_extended\_attribute(text\_value) {#member-create_extended_attribute-9a35c703a615d2c37fac}

Creates a new extended attribute with the field ID which equals to this object's field ID value and the specified text value.

```python
def create_extended_attribute(self, text_value: str, /) -> aspose.tasks.ExtendedAttribute:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`text_value`|`str`|The specified text value.|

### Returns

returns created instance of the [ExtendedAttribute](/tasks/python-net/aspose.tasks/extendedattribute/) class with the fieldID which equals to this object's fieldID value.

### Exceptions
| Exception | Description |
| :- | :- |
|`RuntimeError`|If current [aspose.tasks.ExtendedAttributeDefinition.cf\_type](/tasks/python-net/aspose.tasks/extendedattributedefinition/cf_type/#member-cf_type-902db9ca16d8aaf3daa2) is not 'Text'|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/)

