# eo_format_event_occurrence

<div class="eo-api-since">Since 3.0.0</div>
```
eo_format_event_occurrence( $event_id = false, $occurrence_id = false, $date_format = false, $time_format = false, $seperator = ' &ndash; ', $microdata = true )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 151
- **Package:** utility-functions

Formats the start/end date/time of an occurrence.

This function uses date format for all-day events and appends the time format for all
other events. It then splits this format intelligently by inserting the $seperator
where the formatted start/end datetimes differ.

It will optionally wrap the start & end dates with microdata.

Note: for all-day, non-multi-day events, this will return just the start date.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id = false | The event ID. Defaults to the current event if not provided. |
| `int` | $occurrence\_id = false | The occurrence ID. Defaults to the current occurrence if not provided. |
| `string` | $date\_format = false | How to format the date part of the occurrence's datetime. |
| `string` | $time\_format = false | How to format the time part of the occurrence's datetime. |
| `string` | $seperator = ' &ndash; ' | A string used to seperate differing parts of the formatted start/end datetimes. |
| `bool` | $microdata = true | Whether to wrap the formatted start/end datetimes in microdata |

## Return value

| Type | Description |
| --- | --- |
| `string|\dateTime` | The formatted occurrence start/end date range |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

## Resources

- [PHP Date](http://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
