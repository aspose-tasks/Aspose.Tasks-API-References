---
title: save method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1220
url: /python-net/aspose.tasks/project/save/
---

<a id="member-save"></a>

## save(stream, format) {#member-save-f5bfbe1680212f8f56e3}

Saves the project data to the stream.

```python
def save(self, stream: typing.BinaryIO, format: aspose.tasks.saving.SaveFileFormat, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream.|
|`format`|[`aspose.tasks.saving.SaveFileFormat`](/tasks/python-net/aspose.tasks.saving/savefileformat/)|the specified save file format.[SaveFileFormat](/tasks/python-net/aspose.tasks.saving/savefileformat/)|

## save(stream, options) {#member-save-a47f15faeaf88f1bec12}

Saves the project to a stream using the specified save options.

```python
def save(self, stream: typing.BinaryIO, options: aspose.tasks.saving.SimpleSaveOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|The stream.|
|`options`|[`aspose.tasks.saving.SimpleSaveOptions`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/)|The save options.|

## save(filename) {#member-save-9af96f5fbb87f0343d48}

Saves the project data to the file in mpp format.

```python
def save(self, filename: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`filename`|`str \| os.PathLike[str]`|The file name.|

## save(filename, format) {#member-save-e3bede16e1ae83c7a80e}

Saves the project data to the file.

```python
def save(self, filename: str | os.PathLike[str], format: aspose.tasks.saving.SaveFileFormat, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`filename`|`str \| os.PathLike[str]`|The file name.|
|`format`|[`aspose.tasks.saving.SaveFileFormat`](/tasks/python-net/aspose.tasks.saving/savefileformat/)|The save file format.|

## save(filename, options) {#member-save-35fea3c81b66cdc913de}

Saves the document to a file using the specified save options.

```python
def save(self, filename: str | os.PathLike[str], options: aspose.tasks.saving.SimpleSaveOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`filename`|`str \| os.PathLike[str]`|The file name.|
|`options`|[`aspose.tasks.saving.SimpleSaveOptions`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/)|The save options.|

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

