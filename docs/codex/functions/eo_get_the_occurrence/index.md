# eo_get_the_occurrence

<div class="eo-api-since">Since 3.0.0</div>
```
eo_get_the_occurrence( $event_id, $occurrence_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 271
- **Package:** event-date-functions

Returns an array contining the start and end datetime of the specified occurrence.

The returned array contains two DateTime objects with the keys: 'start' and 'end',

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id |  |
| `int` | $occurrence\_id |  |

## Return value

| Type | Description |
| --- | --- |
| `boolean|array` | False if the occurrence was not found. |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
