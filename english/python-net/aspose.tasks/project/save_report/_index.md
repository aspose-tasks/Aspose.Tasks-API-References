---
title: save_report method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1240
url: /python-net/aspose.tasks/project/save_report/
---

<a id="member-save_report"></a>

## save\_report(stream) {#member-save_report-fedc9f84193dd6020bd8}

Saves the project overview report to the stream.

```python
def save_report(self, stream: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream to save project report to.|

## save\_report(stream, report\_type) {#member-save_report-5204b313ead29e0bd488}

Saves the project report of the specified type to the specified stream.

```python
def save_report(self, stream: typing.BinaryIO, report_type: aspose.tasks.visualization.ReportType, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|the specified stream to save project report to.|
|`report_type`|[`aspose.tasks.visualization.ReportType`](/tasks/python-net/aspose.tasks.visualization/reporttype/)|the specified report type.[ReportType](/tasks/python-net/aspose.tasks.visualization/reporttype/)|

## save\_report(file\_name) {#member-save_report-7e568a092ec98d8b3167}

Saves the project overview report to PDF file.

```python
def save_report(self, file_name: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|The file name.|

## save\_report(file\_name, report\_type) {#member-save_report-663bc3ee074736603236}

Saves the project report of the specified type in PDF format to the specified file path.

```python
def save_report(self, file_name: str | os.PathLike[str], report_type: aspose.tasks.visualization.ReportType, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`file_name`|`str \| os.PathLike[str]`|the specified file name.|
|`report_type`|[`aspose.tasks.visualization.ReportType`](/tasks/python-net/aspose.tasks.visualization/reporttype/)|the specified report type.[ReportType](/tasks/python-net/aspose.tasks.visualization/reporttype/)|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

