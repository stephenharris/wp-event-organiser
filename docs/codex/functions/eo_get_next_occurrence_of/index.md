# eo_get_next_occurrence_of

<div class="eo-api-since">Since 1.6</div>
```
eo_get_next_occurrence_of( $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 511
- **Package:** event-date-functions

Returns an array of datetimes (start and end) corresponding to the next occurrence of an event [eo\_get\_next\_occurrence()](../eo_get_next_occurrence/) on the other hand returns a formated datetime of the start date.

'Next occurrence' means next occurrence that starts, and so will not be a currently running occurrence. To get
the currently running occurrence use [eo\_get\_current\_occurrence\_of()](../eo_get_current_occurrence_of/)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `bool|array` | Array with keys 'start', 'end' and 'occurrence\_id', with corresponding datetime objects / occurrence ID or false if there are no future dates. |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
