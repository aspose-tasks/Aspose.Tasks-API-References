---
title: roll_up_gantt_bars property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 160
url: /python-net/aspose.tasks.saving/saveoptions/roll_up_gantt_bars/
---

<a id="member-roll_up_gantt_bars"></a>

## SaveOptions.roll\_up\_gantt\_bars property {#member-roll_up_gantt_bars-abdd9812daf841b2d9c4}

Gets or sets a value indicating whether subtasks on the summary task bar should be marked. For subtasks, the Rollup field indicates whether information on the subtask Gantt bars will be rolled up to the summary task bar. For summary tasks, the Rollup field indicates whether the summary task bar displays rolled up bars. You must have the Rollup field for summary tasks set to Yes for any subtasks to roll up to them.

```python
@property
def roll_up_gantt_bars(self) -> bool:
    ...

@roll_up_gantt_bars.setter
def roll_up_gantt_bars(self, value: bool) -> None:
    ...
```

### Remarks

Is only applicable when Gantt chart view is rendered.

## See Also

* module [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* class [SaveOptions](/tasks/python-net/aspose.tasks.saving/saveoptions/)

