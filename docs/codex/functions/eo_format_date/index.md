# eo_format_date

<div class="eo-api-since">Since 1.2.0</div>
```
eo_format_date( $dateString = '', $format = 'd-m-Y' )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 91
- **Package:** utility-functions

Formats a date string in the format 'YYYY-MM-DD H:i:s' format or even relative strings like 'today' into a specified format.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $dateString = '' | The date as a string |
| `string` | $format = 'd-m-Y' | How to format the date. DATETIMEOBJ for datetime object. |

## Return value

| Type | Description |
| --- | --- |
| `string|\dateTime` | The formatted date |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_format_datetime_string` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.2.0 |  |

## Resources

- [PHP Date](https://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
