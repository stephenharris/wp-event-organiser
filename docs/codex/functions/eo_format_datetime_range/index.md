# eo_format_datetime_range

<div class="eo-api-since">Since 3.0.0</div>
```
eo_format_datetime_range( $datetime1, $datetime2, $format, $seperator = ' &ndash; ', $is_rtl = null )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 123
- **Package:** utility-functions

Formats two DateTime objects according to a specified format by "spliting"

The function uses a single formatting string to generate a range string like
16th-17th February by intelligtently inserting a seperator where the DateTimes
differ according to the specified format.

If the formatted dates are identical then no seperator is added the behaviour is
is the same as eo\_format\_datetime().

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\dateTime` | $datetime1 | The first datetime object |
| `\dateTime` | $datetime2 | The second datetime object |
| `string` | $format | How to format the date range, see <http://php.net/manual/en/function.date.php> |
| `string` | $seperator = ' &ndash; ' | A string used to seperate differing parts of the formatted DateTimes |
| `bool` | $is\_rtl = null | Whether the formatted date should be written right-to-left. Defaults to is\_rtl(). |

## Return value

| Type | Description |
| --- | --- |
| `string|\dateTime` | The formatted date range |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

## Resources

- [PHP Date](http://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
