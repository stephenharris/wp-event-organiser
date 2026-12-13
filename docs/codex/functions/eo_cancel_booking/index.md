# eo_cancel_booking <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_cancel_booking( $booking_id )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 659
- **Package:** booking-functions

Cancels a booking.

**Note:** This function changed behaviour in 1.6.0. Since 1.6.0 it no longer
permantly deletes a booking, but only 'trashes' it. See `eo_delete_booking()`
on how to permantly delete bookings. Unlike posts, cancelled bookings are *not*
deleted after a set period.
Triggers `eventorganiser_booking_cancelled` action.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | the booking ID |

## Return value

| Type | Description |
| --- | --- |
| `bool` | True on success, false on failure |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_cancel_booking` |  |
| `action` | `eventorganiser_cancelled_booking` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

## Related

- [eo\_delete\_booking()](../eo_delete_booking/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
