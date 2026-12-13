# eo_user_has_bookings <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_user_has_bookings( $user_id, $event_id, $occurrence_id, $status = 'any' )
```

- **Located:** event-organiser-pro/includes/user-bookings.php - line 23
- **Package:** user-booking-functions

Whether a user has previously made a booking. Optionally filter by event and occurrence and status.

By default includes pending bookings. By specifying an event ID this checks if the user has made any bookings
for this event (any occurrence / 'series' booking). By additionally specifying an occurrence ID you can check if
a booking was made for that particular occurrence.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $user\_id | The user's ID |
| `int` | $event\_id | If checking bookings for a particular event, this is the event's ID |
| `int` | $occurrence\_id | If checking bookings for a particular occurrence of an event, this is the occurrence's ID |
| `string` | $status = 'any' | Which status to include. Default 'any' |

## Return value

| Type | Description |
| --- | --- |
| `bool` | Whether the user has made a booking |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
