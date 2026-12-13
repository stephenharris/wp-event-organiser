# eo_confirm_booking <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_confirm_booking( $booking_id, $force_confirmation = false )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 801
- **Package:** booking-functions

Updates a booking status to 'confirmed'

Checks for errors (i.e. over booked events, ticket removed from event etc).
These can be ignored by setting `$force_confirmation` to true.
Returns true on success, false on error (e.g. invalid booking ID), or WP\_Error on failure to confirm booking
(e.g. over booked).

Triggers `eventorganiser_booking_confirmed` action if it confirms the booking.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | the Booking ID |
|  | $force\_confirmation = false |  |

## Return value

| Type | Description |
| --- | --- |
| `\WP_Error|bool` | True on success, false on error or WP\_Error on failure |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_confirm_booking` |  |
| `action` | `eventorganiser_confirmed_booking` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
