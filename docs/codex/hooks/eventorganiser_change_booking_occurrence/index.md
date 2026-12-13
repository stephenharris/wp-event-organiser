# eventorganiser_change_booking_occurrence (action) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/bookings.php - line 917
- **Package:** booking-functions

Triggered when a booking is moved from one occurrence to another

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | The ID of the booking |
| `int` | $new\_occurrence\_id | The ID of the new occurrence |
| `int` | $occurrence\_id | The ID of the occurrence the booking was formerly attached to. |

## Example Usage

```
add_action( 'eventorganiser_change_booking_occurrence', 'my_callback_function', 10, 3 );
function my_callback_function( $booking_id, $new_occurrence_id, $occurrence_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
