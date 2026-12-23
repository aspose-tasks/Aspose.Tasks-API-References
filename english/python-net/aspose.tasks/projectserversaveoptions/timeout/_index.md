---
title: timeout property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.tasks/projectserversaveoptions/timeout/
---

<a id="member-timeout"></a>

## ProjectServerSaveOptions.timeout property {#member-timeout-2b16a0a125bf1e5afb6e}

Gets or sets timeout used when waiting for processing of save project request by a Project Server's queue processing service. The default value for this property is 1 minute.

```python
@property
def timeout(self) -> datetime.timedelta:
    ...

@timeout.setter
def timeout(self, value: datetime.timedelta) -> None:
    ...
```

### Remarks

The processing time may be longer for large projects or in case when Project Server instance is too busy responding to other requests.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [ProjectServerSaveOptions](/tasks/python-net/aspose.tasks/projectserversaveoptions/)

