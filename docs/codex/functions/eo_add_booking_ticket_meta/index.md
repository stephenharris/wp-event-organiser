# eo_add_booking_ticket_meta <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.10.0</div>
```
eo_add_booking_ticket_meta( $booking_ticket_id, $key, $value, $unique = false )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 244
- **Package:** ticket-functions

Add meta data field to a booking ticket

It is **strongly** recommended that you prefix your keys with and underscore.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ticket\_id | Booking ticket ID. |
| `string` | $key | Metadata name. |
| `mixed` | $value | Metadata value. |
| `bool` | $unique = false | Optional, default is false. Whether the same key should not be added. |

## Return value

| Type | Description |
| --- | --- |
| `bool` | False for failure. True for success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.10.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
