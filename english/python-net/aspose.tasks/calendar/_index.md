---
title: Calendar
second_title: Aspose.Tasks for Python via .NET API Reference
description: 
type: docs
weight: 160
url: /python-net/aspose.tasks/calendar/
---

## Calendar class

Represents a calendar used in a project.

**Inheritance:** [aspose.tasks.ICalendar](/tasks/python-net/aspose.tasks/icalendar/)

## Properties
| Name | Description |
| :- | :- |
|<a id="member-base_calendar"></a><a id="member-base_calendar-f9ce22114ab2450c4f25"></a>[`base_calendar`](/tasks/python-net/aspose.tasks/calendar/base_calendar/)|Gets or sets the base calendar on which this calendar depends. Only applicable if the calendar is not a base calendar.|
|<a id="member-exceptions"></a><a id="member-exceptions-b5029c5697a466cdfe0f"></a>[`exceptions`](/tasks/python-net/aspose.tasks/calendar/exceptions/)|Gets CalendarExceptionCollection object. The collection of exceptions that is associated with the calendar.|
|<a id="member-guid"></a><a id="member-guid-2650837cdbce4d2eea03"></a>[`guid`](/tasks/python-net/aspose.tasks/calendar/guid/)|Gets calendar's Guid.|
|<a id="member-is_base_calendar"></a><a id="member-is_base_calendar-c4c396003f84e9dde82c"></a>[`is_base_calendar`](/tasks/python-net/aspose.tasks/calendar/is_base_calendar/)|Gets a value indicating whether the calendar is a base calendar.|
|<a id="member-is_baseline_calendar"></a><a id="member-is_baseline_calendar-7e0a4b582bfed64c16af"></a>[`is_baseline_calendar`](/tasks/python-net/aspose.tasks/calendar/is_baseline_calendar/)|Gets or sets a value indicating whether the calendar is a baseline calendar.|
|<a id="member-name"></a><a id="member-name-bafdcb63e67df2feed40"></a>[`name`](/tasks/python-net/aspose.tasks/calendar/name/)|Gets or sets the name of the calendar.|
|<a id="member-primavera_properties"></a><a id="member-primavera_properties-2d2e2a0d467872213571"></a>[`primavera_properties`](/tasks/python-net/aspose.tasks/calendar/primavera_properties/)|Gets an object containing Primavera-specific properties for a calendar read from Primavera formats.|
|<a id="member-uid"></a><a id="member-uid-fcf11c820db43891de8c"></a>[`uid`](/tasks/python-net/aspose.tasks/calendar/uid/)|Gets or sets the unique identifier of the calendar.|
|<a id="member-week_days"></a><a id="member-week_days-f384d3743e7152edfa6d"></a>[`week_days`](/tasks/python-net/aspose.tasks/calendar/week_days/)|Gets WeekDaysCollection for this calendar. The collection of weekdays that defines the calendar.|
|<a id="member-work_weeks"></a><a id="member-work_weeks-7ff5bc5013a3b5b20286"></a>[`work_weeks`](/tasks/python-net/aspose.tasks/calendar/work_weeks/)|Gets WorkWeekCollections object. The collection of work weeks that is associated with the calendar.|
## Methods
| Name | Description |
| :- | :- |
|<a id="member-__repr__"></a><a id="member-__repr__-614fd5bd7cb9c982df40"></a>[`__repr__()`](/tasks/python-net/aspose.tasks/calendar/__repr__/)|Returns a string representation of the object.|
|<a id="member-delete"></a><a id="member-delete-768fe9e78fd532e6b6bc"></a>[`delete()`](/tasks/python-net/aspose.tasks/calendar/delete/)|Removes calendar from project.|
|<a id="member-get_finish_date_by_start_and_work"></a><a id="member-get_finish_date_by_start_and_work-7ce47a0bc9dc564f37c6"></a>[`get_finish_date_by_start_and_work(start, work)`](/tasks/python-net/aspose.tasks/calendar/get_finish_date_by_start_and_work/#member-get_finish_date_by_start_and_work-7ce47a0bc9dc564f37c6)|Calculates the date when the specified amount of work time will pass according to the calendar.|
|<a id="member-get_finish_date_by_start_and_work-5180512b64226444e734"></a>[`get_finish_date_by_start_and_work(start, work)`](/tasks/python-net/aspose.tasks/calendar/get_finish_date_by_start_and_work/#member-get_finish_date_by_start_and_work-5180512b64226444e734)|Calculates the date when the specified amount of work time will pass according to the calendar.|
|<a id="member-get_intersection_calendar"></a><a id="member-get_intersection_calendar-470b7c54c40df5415377"></a>[`get_intersection_calendar(arg0, arg1)`](/tasks/python-net/aspose.tasks/calendar/get_intersection_calendar/)|Gets [ICalendar](/tasks/python-net/aspose.tasks/icalendar/) instance which can be used to perform calculations on the intersection of work schedules of 2 calendars.|
|<a id="member-get_next_working_day_start"></a><a id="member-get_next_working_day_start-582183f8c7451b6270b9"></a>[`get_next_working_day_start(arg0)`](/tasks/python-net/aspose.tasks/calendar/get_next_working_day_start/)|Calculates next working day start for the specified date.|
|<a id="member-get_previous_working_day_end"></a><a id="member-get_previous_working_day_end-37ef219bc51aada2342f"></a>[`get_previous_working_day_end(arg0)`](/tasks/python-net/aspose.tasks/calendar/get_previous_working_day_end/)|Calculates the end of the previous working date from the specified date.|
|<a id="member-get_start_date_from_finish_and_duration"></a><a id="member-get_start_date_from_finish_and_duration-377048889a6717b45221"></a>[`get_start_date_from_finish_and_duration(finish, duration)`](/tasks/python-net/aspose.tasks/calendar/get_start_date_from_finish_and_duration/#member-get_start_date_from_finish_and_duration-377048889a6717b45221)|Returns start date based on the specified finish date and duration.|
|<a id="member-get_start_date_from_finish_and_duration-c81dac27a9abf0cf872e"></a>[`get_start_date_from_finish_and_duration(finish, duration)`](/tasks/python-net/aspose.tasks/calendar/get_start_date_from_finish_and_duration/#member-get_start_date_from_finish_and_duration-c81dac27a9abf0cf872e)|Returns start date based on specified finish date and duration.|
|<a id="member-get_task_finish_date_from_duration"></a><a id="member-get_task_finish_date_from_duration-874deca6032fdb7105cf"></a>[`get_task_finish_date_from_duration(arg0, arg1)`](/tasks/python-net/aspose.tasks/calendar/get_task_finish_date_from_duration/)|Calculates the task finish date and time from its start date, split parts and the work duration.|
|<a id="member-get_work_start"></a><a id="member-get_work_start-82ba21a007604c3661e9"></a>[`get_work_start(arg0)`](/tasks/python-net/aspose.tasks/calendar/get_work_start/)|Calculates next working time start beginning from the specified date and time.|
|<a id="member-get_working_hours"></a><a id="member-get_working_hours-780a8fffe7c4d580e496"></a>[`get_working_hours(dt)`](/tasks/python-net/aspose.tasks/calendar/get_working_hours/#member-get_working_hours-780a8fffe7c4d580e496)|Returns the amount of working hours at the specified date.|
|<a id="member-get_working_hours-9af39104d310d65f79be"></a>[`get_working_hours(start, finish)`](/tasks/python-net/aspose.tasks/calendar/get_working_hours/#member-get_working_hours-9af39104d310d65f79be)|Return WorkUnit - Start, Finish and Duration of working hours for the specified date time interval.|
|<a id="member-get_working_hours_time_span"></a><a id="member-get_working_hours_time_span-38cdc2939601d3946c02"></a>[`get_working_hours_time_span(arg0, arg1)`](/tasks/python-net/aspose.tasks/calendar/get_working_hours_time_span/)|Returns amount of working hours between the specified dates.|
|<a id="member-get_working_times"></a><a id="member-get_working_times-bcf5d0112ef91b6d3ded"></a>[`get_working_times(arg0)`](/tasks/python-net/aspose.tasks/calendar/get_working_times/)|Returns [WorkingTimeCollection](/tasks/python-net/aspose.tasks/workingtimecollection/) of working times for the specified date.|
|<a id="member-is_day_working"></a><a id="member-is_day_working-655f6e8567f123589861"></a>[`is_day_working(arg0)`](/tasks/python-net/aspose.tasks/calendar/is_day_working/)|Determines whether the specified day is a working day according to the calendar.|
|<a id="member-is_empty"></a><a id="member-is_empty-1d3f4bde553e477a82e3"></a>[`is_empty()`](/tasks/python-net/aspose.tasks/calendar/is_empty/)|Returns whether the calendar doesn't have working hours defined.|
|<a id="member-make_24_hour_calendar"></a><a id="member-make_24_hour_calendar-cb185c1d66a1e294ee00"></a>[`make_24_hour_calendar(arg0)`](/tasks/python-net/aspose.tasks/calendar/make_24_hour_calendar/)|Makes a given Calendar to be a 24Hour Calendar. 24Hours Calendar is a Calendar in which every day of week is working with Round-the-clock working hours.|
|<a id="member-make_night_shift_calendar"></a><a id="member-make_night_shift_calendar-ec826fc644f4d3f1a3d5"></a>[`make_night_shift_calendar(arg0)`](/tasks/python-net/aspose.tasks/calendar/make_night_shift_calendar/)|Makes a given Calendar as Night Shift Calendar.|
|<a id="member-make_standard_calendar"></a><a id="member-make_standard_calendar-aec50b659997fe2a2795"></a>[`make_standard_calendar(arg0)`](/tasks/python-net/aspose.tasks/calendar/make_standard_calendar/)|Creates default standard calendar.|

### Remarks

Calendars are used to define standard working and non-working times. Projects must have one base calendar. Tasks and resources can have their own non-base calendars that are based on a base calendar.

### See Also

* namespace [aspose.tasks](/tasks/python-net/aspose.tasks/)
* assembly [Aspose.Tasks](/tasks/python-net/)

