# eo_format_datetime

<div class="eo-api-since">Since 1.2.0</div>
```
eo_format_datetime( $datetime, $format = 'd-m-Y' )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 27
- **Package:** utility-functions

Formats a datetime object into a specified format and handles translations.

Used by

- [eo\_get\_the\_start()](../eo_get_the_start/)
- [eo\_get\_the\_end()](../eo_get_the_end/)
- [eo\_get\_schedule\_start()](../eo_get_schedule_start/)
- [eo\_get\_schedule\_last()](../eo_get_schedule_last/)

The constant DATETIMEOBJ can be passed to them to get datetime objects
Applies [eventorganiser\_format\_datetime](../../hooks/eventorganiser_format_datetime/) filter

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\dateTime` | $datetime | The datetime to format |
| `string|\constant` | $format = 'd-m-Y' | How to format the date, see <https://php.net/manual/en/function.date.php> or DATETIMEOBJ constant to return the datetime object. |

## Return value

| Type | Description |
| --- | --- |
| `string|\dateTime` | The formatted date |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_format_datetime` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.2.0 |  |

## Resources

- [PHP Date](https://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
