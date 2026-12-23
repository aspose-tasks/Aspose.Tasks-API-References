---
title: read_baseline_projects property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.tasks/primaverareadoptions/read_baseline_projects/
---

<a id="member-read_baseline_projects"></a>

## PrimaveraReadOptions.read\_baseline\_projects property {#member-read_baseline_projects-13969947ad26c317b6d7}

Gets or sets a flag that specifies whether baseline projects should be loaded. The default value is `True`.

```python
@property
def read_baseline_projects(self) -> bool:
    ...

@read_baseline_projects.setter
def read_baseline_projects(self, value: bool) -> None:
    ...
```

### Remarks

The flag is applicable to Primavera XML files containing baseline projects (baselines are not supported by XER format). The option can be set to `False` to speed up loading of a large project with baselines when baseline data is not needed.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [PrimaveraReadOptions](/tasks/python-net/aspose.tasks/primaverareadoptions/)

