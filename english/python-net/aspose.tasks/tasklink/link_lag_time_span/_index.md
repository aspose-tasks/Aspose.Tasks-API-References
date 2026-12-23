---
title: link_lag_time_span property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 50
url: /python-net/aspose.tasks/tasklink/link_lag_time_span/
---

<a id="member-link_lag_time_span"></a>

## TaskLink.link\_lag\_time\_span property {#member-link_lag_time_span-c4da778e2a67b41d5c05}

Gets or sets lag duration, depending on LagFormat.

```python
@property
def link_lag_time_span(self) -> datetime.timedelta:
    ...

@link_lag_time_span.setter
def link_lag_time_span(self, value: datetime.timedelta) -> None:
    ...
```

### Exceptions
| Exception | Description |
| :- | :- |
|`ValueError`|When trying to set the value for TaskLinks where LagFormat is TimeUnitType.Percent.|

### Remarks

Link lag can be a percentage value (LagFormat is TimeUnitType.Percent). In this case the duration is calculated as a percentage of PredTask's duration. Otherwise the method returns TimeSpan value representing TaskLink's lag.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [TaskLink](/tasks/python-net/aspose.tasks/tasklink/)

