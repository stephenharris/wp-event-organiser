# eo_date_interval

<div class="eo-api-since">Since 1.5</div>
```
eo_date_interval( $_date1, $_date2, $format )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 407
- **Package:** utility-functions

Calculates and formats an interval between two days, passed in any order.

It's a PHP 5.2 workaround for [date interval format](https://www.php.net/manual/en/dateinterval.format.php)

This does not correctly handle DST but instead mimics the same buggy behaviour exphibted by PHP's date interval.
See <https://bugs.php.net/bug.php?id=63953>

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\dateTime` | $\_date1 | One date to compare |
| `\dateTime` | $\_date2 | Second date to compare |
| `string` | $format | Used to format the interval. See <https://www.php.net/manual/en/dateinterval.format.php> |

## Return value

| Type | Description |
| --- | --- |
| `string` | Formatted interval. |

## Changelog

| Version | Description |
| --- | --- |
| 1.5 |  |

## Related

- https://bugs.php.net/bug.php?id=63953

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
