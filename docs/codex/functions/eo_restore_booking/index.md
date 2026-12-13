# eo_restore_booking <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_restore_booking( $booking_id )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 707
- **Package:** booking-functions

Restores a cancelled booking.

This function restores a booking from its 'cancelled' status to
the status it was at when it was cancelled.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | the Booking ID |

## Return value

| Type | Description |
| --- | --- |
| `bool` | True on success, false on failure |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_restore_booking` |  |
| `action` | `eventorganiser_restored_booking` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

## Related

- [eo\_delete\_booking()](../eo_delete_booking/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
