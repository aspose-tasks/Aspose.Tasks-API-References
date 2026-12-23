---
title: recalculate method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1160
url: /python-net/aspose.tasks/project/recalculate/
---

<a id="member-recalculate"></a>

## recalculate() {#member-recalculate-872c8d43cbab93693965}

Reschedules all project tasks ids, outline levels, start/finish dates, sets early/late dates, calculates slacks, work and cost fields.

```python
def recalculate(self) -> None:
    ...
```

## recalculate(validate) {#member-recalculate-a2c33c8ef5bc131c4c6d}

Reschedules all project tasks ids, outline levels, start/finish dates, sets early/late dates, calculates slacks, work and cost fields with optional validation.

```python
def recalculate(self, validate: bool, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`validate`|`bool`|If `True` the validation of recalculation will be performed. What data is validated: At the moment only basic validation of task and task link date ranges is implemented. Task's date ranges (e.g. ActualStart - ActualFinish, EarlyStart - EarlyFinish, etc.) as well as Task Links dates will be checked against the date criteria that start date is less or equal than finish date. If any of conditions described above is failed then [RecalculationValidationException](/tasks/python-net/aspose.tasks/recalculationvalidationexception/) will be thrown.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

