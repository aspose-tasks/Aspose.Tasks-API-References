---
title: use_project_default_font property
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 40
url: /python-net/aspose.tasks/fontsettings/use_project_default_font/
---

<a id="member-use_project_default_font"></a>

## FontSettings.use\_project\_default\_font property {#member-use_project_default_font-96e8f29948bf7c2e95b8}

Gets or sets a value indicating whether the default font must be used for rendering.

```python
@property
def use_project_default_font(self) -> bool:
    ...

@use_project_default_font.setter
def use_project_default_font(self, value: bool) -> None:
    ...
```

### Remarks

When the value is False and DefaultFontName is specified, the rendering engine will utilize the font specified by DefaultFontName as a fallback font. Otherwise 'Arial' (if installed) or 'Generic Sans Serif' fonts are used as a fallback font. The fallback font is utilized during the rendering of project view when a text style references a font that is not installed on the current operating system. For greater control over font resolution you can use [aspose.tasks.FontSettings.font\_resolve\_callback](/tasks/python-net/aspose.tasks/fontsettings/font_resolve_callback/#member-font_resolve_callback-da7891070fe4f8adc346) callback.

## See Also

* module [aspose.tasks](/tasks/python-net/aspose.tasks/)
* class [FontSettings](/tasks/python-net/aspose.tasks/fontsettings/)

