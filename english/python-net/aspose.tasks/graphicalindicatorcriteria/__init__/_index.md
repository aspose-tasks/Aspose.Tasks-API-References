---
title: GraphicalIndicatorCriteria constructor
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.tasks/graphicalindicatorcriteria/__init__/
---

<a id="member-__init__"></a>

## GraphicalIndicatorCriteria(row\_type, test, image\_index, value) {#member-__init__-17137d6c033476667b97}

Initializes a new instance of the [GraphicalIndicatorCriteria](/tasks/python-net/aspose.tasks/graphicalindicatorcriteria/) type.

```python
def __init__(self, row_type: aspose.tasks.GraphicalIndicatorCriteriaType, test: aspose.tasks.FilterComparisonType, image_index: int, value: aspose.tasks.GraphicalIndicatorCriteriaValue, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`row_type`|[`aspose.tasks.GraphicalIndicatorCriteriaType`](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriatype/)|value of [GraphicalIndicatorCriteriaType](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriatype/) enum which denotes for which rows the indicator is applied|
|`test`|[`aspose.tasks.FilterComparisonType`](/tasks/python-net/aspose.tasks/filtercomparisontype/)|value of [FilterComparisonType](/tasks/python-net/aspose.tasks/filtercomparisontype/) denoting the type of comparison performed by the criteria.|
|`image_index`|`int`|the index of the image to display when the field meets the criteria|
|`value`|[`aspose.tasks.GraphicalIndicatorCriteriaValue`](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriavalue/)|value used in condition check.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Thrown when incorrect combination of arguments is passed to the constructor.When value of IsWithin of IsNotWithing is passed to test argument.|

## GraphicalIndicatorCriteria(row\_type, test, image\_index, value1, value2) {#member-__init__-93a98aa681279bf06832}

Initializes a new instance of the [GraphicalIndicatorCriteria](/tasks/python-net/aspose.tasks/graphicalindicatorcriteria/) type.

```python
def __init__(self, row_type: aspose.tasks.GraphicalIndicatorCriteriaType, test: aspose.tasks.FilterComparisonType, image_index: int, value1: aspose.tasks.GraphicalIndicatorCriteriaValue, value2: aspose.tasks.GraphicalIndicatorCriteriaValue, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`row_type`|[`aspose.tasks.GraphicalIndicatorCriteriaType`](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriatype/)|value of [GraphicalIndicatorCriteriaType](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriatype/) enum which denotes for which rows the indicator is applied|
|`test`|[`aspose.tasks.FilterComparisonType`](/tasks/python-net/aspose.tasks/filtercomparisontype/)|value of [FilterComparisonType](/tasks/python-net/aspose.tasks/filtercomparisontype/) denoting the type of comparison performed by the criteria.|
|`image_index`|`int`|the index of the image to display when the field meets the criteria|
|`value1`|[`aspose.tasks.GraphicalIndicatorCriteriaValue`](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriavalue/)|values used in condition check.|
|`value2`|[`aspose.tasks.GraphicalIndicatorCriteriaValue`](/tasks/python-net/aspose.tasks/graphicalindicatorcriteriavalue/)|second value (end of interval) used in condition check in case of 'IsWithin' and 'IsNotWithing' conditions.|

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|Thrown when incorrect combination of arguments is passed to the constructor.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [GraphicalIndicatorCriteria](/tasks/python-net/aspose.tasks/graphicalindicatorcriteria/)

