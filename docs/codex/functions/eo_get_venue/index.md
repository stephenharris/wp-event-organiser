# eo_get_venue

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue( $event_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 26
- **Package:** venue-functions

Returns the ID of the venue of an event.

Can be used inside the loop to output the venue id of the current event by not passing an ID.
Otherwise it returns the venue ID of the passed event ID.

### Examples

This function can be used inside the Loop to return the venue ID of the current event

```
$current_events_venue_id = eo_get_venue();
```

To obtain the venue ID of event 23:

```
$venue_id = eo_get_venue(23);
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $event\_id = '' |  |

## Return value

| Type | Description |
| --- | --- |
| `int` | The corresponding venue (event-venue term) ID |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
