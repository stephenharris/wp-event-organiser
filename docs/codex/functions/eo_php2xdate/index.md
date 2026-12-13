# eo_php2xdate

<div class="eo-api-since">Since 2.1.3</div>
```
eo_php2xdate( $phpformat = "" )
```

**Deprecated:** 3.0.0

- **Located:** event-organiser/includes/deprecated.php - line 239
- **Package:** deprecated

Very basic class to convert php date format into xdate date format used for javascript.

Takes a php date format and converts it to [xdate format](http://arshaw.com/xdate/) so
that it can b used in javascript (notably the fullCalendar).

Doesn't support

- L Whether it's a leap year
- N ISO-8601 numeric representation of the day of the week (added in PHP 5.1.0)
- w Numeric representation of the day of the week (0=sun,...)
- z The day of the year (starting from 0)
- t Number of days in the given month
- B Swatch Internet time
- u microseconds
- e Timezone identifier (added in PHP 5.1.0) Examples: UTC, GMT, Atlantic/Azores
- I (capital i) Whether or not the date is in daylight saving time 1 if Daylight Saving Time, 0 otherwise.
- O Difference to Greenwich time (GMT) in hours Example: +0200
- T Timezone abbreviation Examples: EST, MDT ...
- Z Timezone offset in seconds. The offset for timezones west of UTC is always negative, and for those east of UTC is always positive.
- c ISO 8601 date (added in PHP 5) 2004-02-12T15:19:21+00:00
- r RFC 2822 formatted date Example: Thu, 21 Dec 2000 16:01:07 +0200
- U Seconds since the Unix Epoch (January 1 1970 00:00:00 GMT) See also time()

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $phpformat = "" | Format according to <https://php.net/manual/en/function.date.php> |

## Return value

| Type | Description |
| --- | --- |
| `string` | The format translated to xdate format: [http://arshaw.com/xdate/#Formatting](http://arshaw.com/xdate/) |

## Changelog

| Version | Description |
| --- | --- |
| 2.1.3 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
