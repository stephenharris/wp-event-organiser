# eo_get_bookings <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.1</div>
```
eo_get_bookings( $args = array() )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 433
- **Package:** booking-functions

A wrapper for `get\_posts()` to retrieve bookings

This function queries the booking and returns the matching bookings as an array (via `get_posts()`)

Accepts the following arguments:

- **status** - the status of the bookings (e.g. `any`,`confirmed`,`pending`).
- **event\_id** - Get bookings for this event (post ID)
- **occurrence\_id** - Get bookings for this occurrence (occurrence ID)
- **bookee\_id** - Get bookings by user (ID)
- **booking\_id** - Get a particular booking by ID
- **numberposts** - The number of bookings to return
- **orderby** - How to order by the bookings 'date', 'ID', 'price'. Default 'date'.
- **order** - ASC | DESC
- **offset** The number of bookings to offset by in the query

### Example

Displays a list of confirmed bookings for event with ID 1986 and date with ID 2334.

```
$bookings = eo_get_bookings( array(
        'status'=>'confirmed',
        'event_id' => 1986,
        'occurrence_id' => 2334,
     ) );

     if( $bookings ){
        echo '<ul>';
        foreach( $bookings as $booking ){
            printf(
                '<li> %1$s booked %2$s places for %3$s </li>',
                eo_get_booking_meta( $booking->ID, 'bookee_display_name' ),
                eo_get_booking_meta( $booking->ID, 'ticket_quantity' ),
                get_the_title( eo_get_booking_meta( $booking->ID, 'event_id' ) )
            );

        }
        echo '</ul>';
     }
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $args = array() | Array containing submission data |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of booking (post) objects matching criteria |

## Changelog

| Version | Description |
| --- | --- |
| 1.1 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
