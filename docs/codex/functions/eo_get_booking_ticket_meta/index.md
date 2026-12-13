# eo_get_booking_ticket_meta <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.10.0</div>
```
eo_get_booking_ticket_meta( $booking_ticket_id, $key = '', $single = false )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 226
- **Package:** ticket-functions

Retrieve post meta field for a booking ticket.

This function returns the values of the venue meta with the specified key from the specified venue. (Specified by the venue ID - the taxonomy term ID).

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ticket\_id | Booking ticket ID. |
| `string` | $key = '' | Optional. The meta key to retrieve. By default, returns data for all keys. |
| `bool` | $single = false | Whether to return a single value. |

## Return value

| Type | Description |
| --- | --- |
| `mixed` | Will be an array if $single is false. Will be value of meta data field if $single is true. |

## Changelog

| Version | Description |
| --- | --- |
| 1.10.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
