# eo_get_booking_meta <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_get_booking_meta( $booking_id, $key, $single = true )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 269
- **Package:** booking-functions

Retrieves 'core' booking meta. You should use `get\_post\_meta()` for 'non-core' booking meta/custom fields.

Available keys are:

- **bookee** - The bookee ID. 0 if its a guest booking.
- **bookee\_first\_name** - The bookee's first name
- **bookee\_last\_name** - The bookee's last name (if provided).
- **bookee\_display\_name** - The bookee's display name (as selected in profile).
- **bookee\_email** - The bookee's email address
- **booking\_notes** - The booking notes
- **event\_id** - The ID of the event the booking is for
- **occurrence\_id** The ID of the occurrence the booking is for
- **date** - The date the booking was made
- **ticket\_quantity** - The number of tickets contained in the booking
- **booking\_amount** - The total amount the booking came to (as a float)
- **meta\_{$ID}** - The value entered for booking form element with ID $ID.

Applies the filter `eventorganiser_get_booking_meta_{$key}` to the returned value.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\id` | $booking\_id | The booking (post) ID |
| `string` | $key | The booking meta key |
| `bool` | $single = true | Whether to return a single value |

## Return value

| Type | Description |
| --- | --- |
| `mixed` | Will be an array if `$single` is false. Will be value of meta data field if `$single` is true. |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
