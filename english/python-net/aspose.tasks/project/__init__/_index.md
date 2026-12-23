---
title: Project constructor
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 10
url: /python-net/aspose.tasks/project/__init__/
---

<a id="member-__init__"></a>

## Project() {#member-__init__-d41384d70e3c80a1ed07}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class.

```python
def __init__(self) -> None:
    ...
```

## Project(settings) {#member-__init__-e064d6b5d8ddd161cade}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class to read data from a database which is specified by the instance of the [DbSettings](/tasks/python-net/aspose.tasks.connectivity/dbsettings/) class.

```python
def __init__(self, settings: aspose.tasks.connectivity.DbSettings, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`settings`|[`aspose.tasks.connectivity.DbSettings`](/tasks/python-net/aspose.tasks.connectivity/dbsettings/)|the specified instance of the [DbSettings](/tasks/python-net/aspose.tasks.connectivity/dbsettings/) class.|

## Project(stream) {#member-__init__-0fa4c229348edf8e8d3b}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a stream.

```python
def __init__(self, stream: typing.BinaryIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|Stream to load a template from.|

## Project(stream: typing.BinaryIO, options: aspose.tasks.LoadOptions, /) -&gt; None {#member-__init__-e7a94fe90ceb7ee63e6c}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from the Stream with the specified instance of the [LoadOptions](/tasks/python-net/aspose.tasks/loadoptions/) class.

```python
def __init__(self, stream: typing.BinaryIO, options: aspose.tasks.LoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|Stream of the Project System.IO.Streamclass|
|`options`|[`aspose.tasks.LoadOptions`](/tasks/python-net/aspose.tasks/loadoptions/)|the specified instance of the [LoadOptions](/tasks/python-net/aspose.tasks/loadoptions/)class|

## Project(stream, parse\_error\_handler) {#member-__init__-3f3ebf1e0d68cfaf0984}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template(existent mpp or mpt file).

```python
def __init__(self, stream: typing.BinaryIO, parse_error_handler: aspose.tasks.ParseErrorCallback | typing.Callable[[typing.Any, aspose.tasks.ParseErrorArgs], typing.Any], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|Stream to load a template from.|
|`parse_error_handler`|[`aspose.tasks.ParseErrorCallback`](/tasks/python-net/aspose.tasks/parseerrorcallback/) `\| typing.Callable[[typing.Any,` [`aspose.tasks.ParseErrorArgs`](/tasks/python-net/aspose.tasks/parseerrorargs/)`], typing.Any]`|the specified callback method to handle xml parse errors.|

## Project(stream: typing.BinaryIO, options: aspose.tasks.PrimaveraReadOptions, /) -&gt; None {#member-__init__-73713fe9deabd410f2a1}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from the Stream with the specified instance of the [PrimaveraReadOptions](/tasks/python-net/aspose.tasks/primaverareadoptions/) class.

```python
def __init__(self, stream: typing.BinaryIO, options: aspose.tasks.PrimaveraReadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|Stream of the Project System.IO.Streamclass|
|`options`|[`aspose.tasks.PrimaveraReadOptions`](/tasks/python-net/aspose.tasks/primaverareadoptions/)|the specified instance of the [PrimaveraReadOptions](/tasks/python-net/aspose.tasks/primaverareadoptions/)class which allows to customize reading of Primavera formats (XER or XML).|

## Project(stream, protection\_password) {#member-__init__-9c135ab93420f6b1eed5}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template(existent mpp or mpt file).

```python
def __init__(self, stream: typing.BinaryIO, protection_password: str, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`stream`|`typing.BinaryIO`|Stream to load a template from.|
|`protection_password`|`str`|Protection password.|

### Remarks

Reading password protected files currently supported for MSP 2003 file format only.

## Project(reader) {#member-__init__-37471b16d3069869afbd}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a StreamReader instance.

```python
def __init__(self, reader: typing.TextIO, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`reader`|`typing.TextIO`|The stream reader where to load a template from.|

## Project(project\_template) {#member-__init__-5f957a95da448521c8a9}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template (existent mpp or mpt file).

```python
def __init__(self, project_template: str | os.PathLike[str], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project_template`|`str \| os.PathLike[str]`|Path to template to create project from.|

## Project(project\_template: str | os.PathLike\[str\], options: aspose.tasks.LoadOptions, /) -&gt; None {#member-__init__-0766e3ce94c99a66d1ff}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template (existent mpp or mpt file) with the specified instance of the [LoadOptions](/tasks/python-net/aspose.tasks/loadoptions/) class.

```python
def __init__(self, project_template: str | os.PathLike[str], options: aspose.tasks.LoadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project_template`|`str \| os.PathLike[str]`|Path to template to create project from|
|`options`|[`aspose.tasks.LoadOptions`](/tasks/python-net/aspose.tasks/loadoptions/)|the specified instance of the [LoadOptions](/tasks/python-net/aspose.tasks/loadoptions/) class.|

## Project(project\_template, parse\_error\_handler) {#member-__init__-7bec7aae4345b2c5ea6b}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template (existent mpp or mpt file).

```python
def __init__(self, project_template: str | os.PathLike[str], parse_error_handler: aspose.tasks.ParseErrorCallback | typing.Callable[[typing.Any, aspose.tasks.ParseErrorArgs], typing.Any], /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project_template`|`str \| os.PathLike[str]`|Path to template to create project from.|
|`parse_error_handler`|[`aspose.tasks.ParseErrorCallback`](/tasks/python-net/aspose.tasks/parseerrorcallback/) `\| typing.Callable[[typing.Any,` [`aspose.tasks.ParseErrorArgs`](/tasks/python-net/aspose.tasks/parseerrorargs/)`], typing.Any]`|the specified callback method to handle xml parse errors.|

## Project(project\_template: str | os.PathLike\[str\], options: aspose.tasks.PrimaveraReadOptions, /) -&gt; None {#member-__init__-dc3fe79ba912536fd415}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a template (existent MPP or MPT file) with the specified instance of the [PrimaveraReadOptions](/tasks/python-net/aspose.tasks/primaverareadoptions/) class.

```python
def __init__(self, project_template: str | os.PathLike[str], options: aspose.tasks.PrimaveraReadOptions, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project_template`|`str \| os.PathLike[str]`|Path to template to create project from|
|`options`|[`aspose.tasks.PrimaveraReadOptions`](/tasks/python-net/aspose.tasks/primaverareadoptions/)|the specified instance of the [PrimaveraReadOptions](/tasks/python-net/aspose.tasks/primaverareadoptions/) class.|

## Project(project\_template, protection\_password) {#member-__init__-acd005f9150f57884796}

Initializes a new instance of the [Project](/tasks/python-net/aspose.tasks/project/) class from a password protected template (existent mpp or mpt file).

```python
def __init__(self, project_template: str | os.PathLike[str], protection_password: str, /) -> None:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`project_template`|`str \| os.PathLike[str]`|Path to template to create project from.|
|`protection_password`|`str`|Protection password.|

### Remarks

Reading password protected files currently supported for MSP 2003 file format only.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

