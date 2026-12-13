# eo_php2jquerydate

<div class="eo-api-since">Since 2.1.3</div>
```
eo_php2jquerydate( $phpformat )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 594
- **Package:** utility-functions

Converts php date format into jQuery UI date format.

Takes a php date format and converts it to [href="http://docs.jquery.com/UI/Datepicker/formatDate">http://docs.jquery.com/UI/Datepicker/formatDate](http://codex.wp-event-organiser.com/<a) so
that it can b used in javascript (i.e. by the datepicker).

**Please note that this function does not convert time formats**

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $phpformat | Format according to <https://php.net/manual/en/function.date.php> |

## Return value

| Type | Description |
| --- | --- |
| `string` | The format translated to xdate format: <http://docs.jquery.com/UI/Datepicker/formatDate> |

## Changelog

| Version | Description |
| --- | --- |
| 2.1.3 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
