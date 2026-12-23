---
title: value_list property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 240
url: /python-net/aspose.tasks/extendedattributedefinition/value_list/
---

<a id="member-value_list"></a>

## ExtendedAttributeDefinition.value\_list property {#member-value_list-bfd998d67bb39b046971}

Gets the List&lt;Value&gt; ValueList.

```python
@property
def value_list(self) -> typing.MutableSequence[aspose.tasks.Value]:
    ...
```

### Remarks

When values of extended attributes are specified as properties of elements in the schema, they may either be specified by values or by references to the values contained in this list. Applications may assume ordering of the list by ordering specified here. Currently supported for MSP 2003/2007 Xml and MSP 2003 mpp formats. Do not change this list directly. Use ExtendedAttributeDefinition.AddLookupValue/RemoveLookupValue methods instead.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ExtendedAttributeDefinition](/tasks/python-net/aspose.tasks/extendedattributedefinition/)

