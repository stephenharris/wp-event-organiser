# eo_delete_booking_ticket_meta <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.5.0</div>
```
eo_delete_booking_ticket_meta( $booking_ticket_id, $key, $value = '', $delete_all = false )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 284
- **Package:** ticket-functions

Remove metadata matching criteria from a booking ticket.

You can match based on the key, or key and value. Removing based on key and
value, will keep from removing duplicate metadata with the same key. It also
allows removing all metadata matching key, if needed.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ticket\_id | Booking ticket ID. |
| `string` | $key | Metadata key. |
| `mixed` | $value = '' | Optional. Metadata value. |
| `bool` | $delete\_all = false | Optional, default is false. If true, delete matching metadata entries for all tickets, ignoring the booking ticket id. |

## Return value

| Type | Description |
| --- | --- |
| `bool` | False for failure. True for success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.5.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
