# eo_get_event_datetime_format

```
eo_get_event_datetime_format( $event_id = false, $date_format = false, $time_format = false )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1833
- **Package:** event-functions

Helper function to generate a datetime format for an event's date.

If the event is an all day event, the date format is returned. If it
is not an all-day event, the time format appended to the time format
and that is returned.

If date/time formats are not provided, the site's settings are used.
Can be used inside the loop.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id = false |  |
| `string` | $date\_format = false |  |
| `string` | $time\_format = false |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
