---
title: skip_summary_assignments property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 30
url: /python-net/aspose.tasks.saving/primaveraxmlsaveoptions/skip_summary_assignments/
---

<a id="member-skip_summary_assignments"></a>

## PrimaveraXmlSaveOptions.skip\_summary\_assignments property {#member-skip_summary_assignments-e86e2c5b4639d4b85f24}

Gets or sets a value indicating whether assignments of resources to summary tasks should be skipped during export.

```python
@property
def skip_summary_assignments(self) -> bool:
    ...

@skip_summary_assignments.setter
def skip_summary_assignments(self, value: bool) -> None:
    ...
```

### Remarks

Primavera software doesn't support assignments of resources to summary (WBS) tasks. Thus, export of such assignments can result in an invalid file according to Primavera's model. If `True`, assignments to summary tasks are skipped during export. If `False` (the default value), an exception will be thrown if assignment to a summary task is encountered during export.

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [PrimaveraXmlSaveOptions](/tasks/python-net/aspose.tasks.saving/primaveraxmlsaveoptions/)

