# eo_update_booking_ticket_meta <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.10.0</div>
```
eo_update_booking_ticket_meta( $booking_ticket_id, $key, $value, $prev_value = '' )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 264
- **Package:** ticket-functions

Update booking ticket meta field.

Use the $prev\_value parameter to differentiate between meta fields with the
same key and booking ticket ID. This may be used in place of [eo\_add\_booking\_ticket\_meta()](../eo_add_booking_ticket_meta/) function.

It is **strongly** recommended that you prefix your keys with and underscore.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ticket\_id | Booking ticket ID. |
| `string` | $key | Metadata key. |
| `mixed` | $value | Metadata value. |
| `mixed` | $prev\_value = '' | Optional. Previous value to check before removing. |

## Return value

| Type | Description |
| --- | --- |
| `bool` | False on failure, true if success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.10.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
