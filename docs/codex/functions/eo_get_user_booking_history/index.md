# eo_get_user_booking_history <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.2</div>
```
eo_get_user_booking_history( $user_id )
```

- **Located:** event-organiser-pro/includes/user-bookings.php - line 121
- **Package:** user-booking-functions

Gets bookings a user has made.

Bookings include confirmed and pending bookings.

### Example

Display a user's previous bookings

```
if( get_current_user_id() ){
       $bookings = eo_get_user_booking_history( get_current_user_id() );
       if( $bookings ){
        echo '<ul>';
        foreach( $bookings as $booking ){
            printf(
                '<li> You booked %1$d tickets for %2$s on %3$s </li>',
                eo_get_booking_meta( $booking->ID, 'ticket_quantity' ),
                get_the_title( eo_get_booking_meta( $booking->ID, 'event_id' ) ),
                eo_get_booking_date( $booking->ID, 'jS F Y' ),
            );
        }
        echo '</ul>';
        }
     }
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\unknown_type` | $user\_id |  |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of bookings the user has made |

## Changelog

| Version | Description |
| --- | --- |
| 1.2 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
