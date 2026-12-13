# eo_check_datetime

<div class="eo-api-since">Since 1.9.5</div>
```
eo_check_datetime( $format, $datetime_string, $timezone = false )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 811
- **Package:** utility-functions

Converts a datetime string and the intended format to a DateTime object.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $format | The format the date string is given in |
| `string` | $datetime\_string | The date string to be cast to a DateTime object |
| `\DateTimeZone` | $timezone = false | The timezone of the datetime string. Defaults to site timezone. |

## Return value

| Type | Description |
| --- | --- |
| `boolean|\DateTime` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.9.5 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
