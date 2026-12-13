# eo_get_current_occurrence_of

<div class="eo-api-since">Since 1.7</div>
```
eo_get_current_occurrence_of( $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 567
- **Package:** event-date-functions

Returns an array of datetimes (start and end) corresponding to the current occurrence of an event.

If the event has multiple overlapping occurrences currently running, returns the one with the latest start date.
To get the next occurrence[eo\_get\_next\_occurrence\_of()](../eo_get_next_occurrence_of/)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array with keys 'start' and 'end', with corresponding datetime objects |

## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
