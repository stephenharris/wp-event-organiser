# eo_delete_booking <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.6</div>
```
eo_delete_booking( $booking_id )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 754
- **Package:** booking-functions

\*\*Permanantly\*\* deletes a booking it. This cannot be undone.

Deletes corresponding tickets from the booking\_tickets table and
triggers `eventorganiser_booking_deleted` action. To only cancel
and not delete a booking see `eo_cancel_booking()`.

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
| `action` | `eventorganiser_delete_booking` |  |
| `action` | `eventorganiser_deleted_booking` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
