---
title: get_page_count method
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 1120
url: /python-net/aspose.tasks/project/get_page_count/
---

<a id="member-get_page_count"></a>

## get\_page\_count() {#member-get_page_count-dddfbdd196f33b6fdbca}

Returns page count for the project to be rendered using default [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/)(Days).

```python
def get_page_count(self) -> int:
    ...
```

### Returns

Page count to be rendered.

## get\_page\_count(save\_options) {#member-get_page_count-1c8946d9126d2a22a820}

Returns page count for the project to be rendered using given [SaveOptions](/tasks/python-net/aspose.tasks.saving/saveoptions/).

```python
def get_page_count(self, save_options: aspose.tasks.saving.SaveOptions, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`save_options`|[`aspose.tasks.saving.SaveOptions`](/tasks/python-net/aspose.tasks.saving/saveoptions/)|The save options to get page count for.|

### Returns

a page count to be rendered.

## get\_page\_count(page\_size, scale) {#member-get_page_count-fdb1baf70f6758c8448c}

Returns page count for the project to be rendered using given [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/) and [PageSize](/tasks/python-net/aspose.tasks.visualization/pagesize/).

```python
def get_page_count(self, page_size: aspose.tasks.visualization.PageSize, scale: aspose.tasks.visualization.Timescale, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`page_size`|[`aspose.tasks.visualization.PageSize`](/tasks/python-net/aspose.tasks.visualization/pagesize/)|The size to get page count for.|
|`scale`|[`aspose.tasks.visualization.Timescale`](/tasks/python-net/aspose.tasks.visualization/timescale/)|The scale to get page count for.|

### Returns

Page count to be rendered.

## get\_page\_count(page\_size, scale, start\_date, end\_date) {#member-get_page_count-22ead0ea2b0137b2e8ed}

Returns page count for the project to be rendered using given [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/), [PresentationFormat](/tasks/python-net/aspose.tasks.visualization/presentationformat/) and date range.

```python
def get_page_count(self, page_size: aspose.tasks.visualization.PageSize, scale: aspose.tasks.visualization.Timescale, start_date: datetime.datetime, end_date: datetime.datetime, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`page_size`|[`aspose.tasks.visualization.PageSize`](/tasks/python-net/aspose.tasks.visualization/pagesize/)|The size to get page count for.|
|`scale`|[`aspose.tasks.visualization.Timescale`](/tasks/python-net/aspose.tasks.visualization/timescale/)|The scale to get page count for.|
|`start_date`|`datetime.datetime`|The start date to get page count for.|
|`end_date`|`datetime.datetime`|The end date to get page count for.|

### Returns

Page count to be rendered.

## get\_page\_count(format) {#member-get_page_count-6bde643adb7485c4c8f9}

Returns page count for the project to be rendered using default [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/)(Days) and given [PresentationFormat](/tasks/python-net/aspose.tasks.visualization/presentationformat/)

```python
def get_page_count(self, format: aspose.tasks.visualization.PresentationFormat, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`format`|[`aspose.tasks.visualization.PresentationFormat`](/tasks/python-net/aspose.tasks.visualization/presentationformat/)|The format to get page count for.|

### Returns

Page count to be rendered.

## get\_page\_count(format, scale) {#member-get_page_count-6c70162736388deb26e0}

Returns page count for the project to be rendered using given [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/) and [PresentationFormat](/tasks/python-net/aspose.tasks.visualization/presentationformat/).

```python
def get_page_count(self, format: aspose.tasks.visualization.PresentationFormat, scale: aspose.tasks.visualization.Timescale, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`format`|[`aspose.tasks.visualization.PresentationFormat`](/tasks/python-net/aspose.tasks.visualization/presentationformat/)|The format to get page count for.|
|`scale`|[`aspose.tasks.visualization.Timescale`](/tasks/python-net/aspose.tasks.visualization/timescale/)|The scale to get page count for.|

### Returns

a page count to be rendered.

## get\_page\_count(scale) {#member-get_page_count-d38b0b7dd66f67f03afb}

Returns page count for the project to be rendered using given [Timescale](/tasks/python-net/aspose.tasks.visualization/timescale/).

```python
def get_page_count(self, scale: aspose.tasks.visualization.Timescale, /) -> int:
    ...
```

### Parameters
| Parameter | Type | Description |
| :- | :- | :- |
|`scale`|[`aspose.tasks.visualization.Timescale`](/tasks/python-net/aspose.tasks.visualization/timescale/)|The scale to get page count for.|

### Returns

Page count to be rendered.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [Project](/tasks/python-net/aspose.tasks/project/)

