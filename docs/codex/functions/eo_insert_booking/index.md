# eo_insert_booking <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_insert_booking( $booking )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 56
- **Package:** booking-functions

Inserts a booking for an event.

The $booking array expects:

- **booking\_user** (int) ID of bookee
- **event\_id** (int) Event (post ID)
- **occurrence\_id** (int) Occurrence id - 0 if booking is for entire series
- **booking\_date** (string) Date in 'Y-m-d H:i:s' format. Leave blank for current time.
- **booking\_notes** (string) Any booking notes. Optional.
- **booking\_status** (string). 'confirmed' or 'pending'. Default 'pending'
- **tickets** (array) Array of form ticket ID => qty
- **transaction\_id** (string) A transaction number (e.g. gateway's ID for this booking). Optional.

### Example

```
$booking = array(
        'booking_user' => 1,
        'booking_status' => 'pending',
        'event_id' => 127,
        'occurrence_id' => 234,
        'ticketinstances'=> array(
            13 => array( //1 ticket of type ID 13
                array( 'eocid' => 'eoc1', 'type' => 13 ),
            ),
            16 => array( //3 tickets of type ID 16
                array( 'eocid' => 'eoc2', 'type' => 16 ),
                array( 'eocid' => 'eoc3', 'type' => 16 ),
                array( 'eocid' => 'eoc4', 'type' => 16 ),
            ),
         ),
   );
   $booking_id = eo_insert_booking( $booking );
```

The client (or temproary ID), eocid, should be unique to the booking.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $booking | Array containing booking data |

## Return value

| Type | Description |
| --- | --- |
| `int` | Booking ID or 0 on failure |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_new_booking` |  |
| `action` | `eventorganiser_transition_booking_status` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |
| 1.11.0 | Use 'ticketinstances' to create tickets for the booking as demonstrated above, not a 'tickets' argument with an array mapping ticket type to quantity. |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
