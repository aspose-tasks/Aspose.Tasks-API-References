---
title: SaveOptions
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 120
url: /python-net/aspose.tasks.saving/saveoptions/
---

## SaveOptions class

This is an abstract base class for classes that allow the user to specify additional options when saving a project into a particular format.

**Inheritance:** [aspose.tasks.saving.SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/)

## Properties
| Name | Description |
| :- | :- |
|<a id="member-bar_styles"></a><a id="member-bar_styles-f85eba2d2aba84df8cf4"></a>[`bar_styles`](/tasks/python-net/aspose.tasks.saving/saveoptions/bar_styles/)|Gets or sets the list of the instances of the [BarStyle](/tasks/python-net/aspose.tasks.visualization/barstyle/) class that appear in project view.|
|<a id="member-custom_page_size"></a><a id="member-custom_page_size-b4b0b3098b1cc7f42067"></a>[`custom_page_size`](/tasks/python-net/aspose.tasks.saving/saveoptions/custom_page_size/)|Gets or sets the custom page size in points (1 point = 1/72 of inch).|
|<a id="member-draw_non_working_time"></a><a id="member-draw_non_working_time-2e3fb9c496da18e285ad"></a>[`draw_non_working_time`](/tasks/python-net/aspose.tasks.saving/saveoptions/draw_non_working_time/)|Gets or sets a value indicating whether non-working time should be drawn (Default value is TRUE).|
|<a id="member-end_date"></a><a id="member-end_date-2b829cf0025241446609"></a>[`end_date`](/tasks/python-net/aspose.tasks.saving/saveoptions/end_date/)|Gets or sets a date to finish rendering to.|
|<a id="member-fit_content"></a><a id="member-fit_content-16e82b473e8511ad8d8e"></a>[`fit_content`](/tasks/python-net/aspose.tasks.saving/saveoptions/fit_content/)|Gets or sets a value indicating whether row height should be increased to fit its content.|
|<a id="member-gridlines"></a><a id="member-gridlines-239665e36f09e6d4fc3a"></a>[`gridlines`](/tasks/python-net/aspose.tasks.saving/saveoptions/gridlines/)|Gets or sets a list of [Gridline](/tasks/python-net/aspose.tasks.visualization/gridline/) that appear in project view.|
|<a id="member-is_portrait"></a><a id="member-is_portrait-7e457501ba449a6221e2"></a>[`is_portrait`](/tasks/python-net/aspose.tasks.saving/saveoptions/is_portrait/)|Gets or sets a value indicating whether the page orientation is portrait; returns `False` if the page orientation is landscape.|
|<a id="member-legend_drawing_options"></a><a id="member-legend_drawing_options-fb2a2ec072c9ce5b2e1f"></a>[`legend_drawing_options`](/tasks/python-net/aspose.tasks.saving/saveoptions/legend_drawing_options/)|Gets or sets a value which define how to render a legend. Default value is LegendDrawingOptions.OnEveryPage.|
|<a id="member-legend_items"></a><a id="member-legend_items-28ef5e51eacb37e14246"></a>[`legend_items`](/tasks/python-net/aspose.tasks.saving/saveoptions/legend_items/)|Gets or sets an array of PageLegendItem which define which bars should be rendered in page legend. If `None`, the default items are rendered.|
|<a id="member-mark_critical_tasks"></a><a id="member-mark_critical_tasks-70a005e6eb7d1a2dac6d"></a>[`mark_critical_tasks`](/tasks/python-net/aspose.tasks.saving/saveoptions/mark_critical_tasks/)|Gets or sets a value indicating whether critical tasks should be displayed in red color (Default value is FALSE).|
|<a id="member-non_working_time_color"></a><a id="member-non_working_time_color-b67767fc3fbf9aa7d1be"></a>[`non_working_time_color`](/tasks/python-net/aspose.tasks.saving/saveoptions/non_working_time_color/)|Gets or sets the non-working time color.|
|<a id="member-page_count"></a><a id="member-page_count-22e82b669eb2dbb92ee9"></a>[`page_count`](/tasks/python-net/aspose.tasks.saving/saveoptions/page_count/)|Gets or sets the number of pages of project.|
|<a id="member-page_size"></a><a id="member-page_size-0c6a2b123aded75a367b"></a>[`page_size`](/tasks/python-net/aspose.tasks.saving/saveoptions/page_size/)|Gets or sets the size of page to be rendered (Default value is PageSize.A4).|
|<a id="member-presentation_format"></a><a id="member-presentation_format-29d37e27726a9052c6da"></a>[`presentation_format`](/tasks/python-net/aspose.tasks.saving/saveoptions/presentation_format/)|Gets or sets the [aspose.tasks.saving.SaveOptions.presentation\_format](/tasks/python-net/aspose.tasks.saving/saveoptions/presentation_format/#member-presentation_format-29d37e27726a9052c6da) in which the document will be saved.|
|<a id="member-render_to_single_page"></a><a id="member-render_to_single_page-47cab89986a61a61f1f1"></a>[`render_to_single_page`](/tasks/python-net/aspose.tasks.saving/saveoptions/render_to_single_page/)|Gets or sets a value indicating whether a project should be rendered to a single page when project is saved in graphical format. The page size will be changed so the rendered project can be fit on one page.|
|<a id="member-roll_up_gantt_bars"></a><a id="member-roll_up_gantt_bars-abdd9812daf841b2d9c4"></a>[`roll_up_gantt_bars`](/tasks/python-net/aspose.tasks.saving/saveoptions/roll_up_gantt_bars/)|Gets or sets a value indicating whether subtasks on the summary task bar should be marked. For subtasks, the Rollup field indicates whether information on the subtask Gantt bars will be rolled up to the summary task bar. For summary tasks, the Rollup field indicates whether the summary task bar displays rolled up bars. You must have the Rollup field for summary tasks set to Yes for any subtasks to roll up to them.|
|[`save_format`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/save_format/)|Gets or sets the format in which the document will be saved if this save options object is used. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|<a id="member-start_date"></a><a id="member-start_date-cb56167bd4df55e1effc"></a>[`start_date`](/tasks/python-net/aspose.tasks.saving/saveoptions/start_date/)|Gets or sets the date to start rendering from.|
|<a id="member-task_link_drawing_callback"></a><a id="member-task_link_drawing_callback-5bdcb1930dc4fd635e4e"></a>[`task_link_drawing_callback`](/tasks/python-net/aspose.tasks.saving/saveoptions/task_link_drawing_callback/)|Gets or sets a callback that can be used to customize some aspects of task links rendering.|
|[`tasks_comparer`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/tasks_comparer/)|Gets or sets the comparer to sort tasks on Gantt chart and Task Sheet chart. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|[`tasks_filter`](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/tasks_filter/)|Gets or sets the condition which is used to filter tasks rendered on Gantt, Task Sheet and Task Usage charts. (Inherited from [SimpleSaveOptions](/tasks/python-net/aspose.tasks.saving/simplesaveoptions/))|
|<a id="member-text_styles"></a><a id="member-text_styles-c93abfb404fef5177cc8"></a>[`text_styles`](/tasks/python-net/aspose.tasks.saving/saveoptions/text_styles/)|Gets or sets the list of text styles that applied during rendering of a project view.|
|<a id="member-timescale"></a><a id="member-timescale-cddaea24953f4e55f0a6"></a>[`timescale`](/tasks/python-net/aspose.tasks.saving/saveoptions/timescale/)|Gets or sets the [aspose.tasks.saving.SaveOptions.timescale](/tasks/python-net/aspose.tasks.saving/saveoptions/timescale/#member-timescale-cddaea24953f4e55f0a6) value which is used to control how timescale (if present) is rendered when project is saved to graphical format.|
|<a id="member-timescale_fit_behavior"></a><a id="member-timescale_fit_behavior-2c438bd600ebc13d6a05"></a>[`timescale_fit_behavior`](/tasks/python-net/aspose.tasks.saving/saveoptions/timescale_fit_behavior/)|Gets or sets a behavior which define how to align right end of the timescale with the page end.|
|<a id="member-use_gradient_brush"></a><a id="member-use_gradient_brush-dad7e8274cd1dc1bd63b"></a>[`use_gradient_brush`](/tasks/python-net/aspose.tasks.saving/saveoptions/use_gradient_brush/)|Gets or sets a value indicating whether gradient brush should be used when rendering Gantt Chart.|
|<a id="member-view"></a><a id="member-view-f0a4f3a3de435832bc7b"></a>[`view`](/tasks/python-net/aspose.tasks.saving/saveoptions/view/)|Gets or sets a list of the view columns to render ([GanttChartColumn](/tasks/python-net/aspose.tasks.visualization/ganttchartcolumn/)). If not set then task ids, task names, start and finish are rendered only. If both View and [aspose.tasks.saving.SaveOptions.view\_settings](/tasks/python-net/aspose.tasks.saving/saveoptions/view_settings/#member-view_settings-b6fdf91d6393b9726627) properties are set, columns from View overrides columns from ViewSettings.|
|<a id="member-view_settings"></a><a id="member-view_settings-b6fdf91d6393b9726627"></a>[`view_settings`](/tasks/python-net/aspose.tasks.saving/saveoptions/view_settings/)|Gets or sets a view ([aspose.tasks.saving.SaveOptions.view](/tasks/python-net/aspose.tasks.saving/saveoptions/view/#member-view-f0a4f3a3de435832bc7b)) to render. You can use this options to explicitly specify which view should be saved to PDF, HTML or Image formats. If this property is set, [PresentationFormat](/tasks/python-net/aspose.tasks.visualization/presentationformat/) property is ignored when project is saved. View should be from one of the following screen (([aspose.tasks.View.screen](/tasks/python-net/aspose.tasks/view/screen/#member-screen-7c8d93f5e5223e74e717))): (Gantt, TaskSheet, TaskUsage, ResourceSheet, ResourceUsage)|

### Remarks

An instance of any derived class from SaveOptions class is passed to the stream Save or string Save overloads for the user to define custom options when saving a document.

### See Also

* namespace [aspose.tasks.saving](/tasks/python-net/aspose.tasks.saving/)
* assembly [Aspose.Tasks](/tasks/python-net/)

