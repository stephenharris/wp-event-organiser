# eventorganiser_delete_booking (action) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/bookings.php - line 767
- **Package:** booking-functions

Triggered immediately before a booking is permanantly deleted

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | The ID of the booking |

## Example Usage

```
add_action( 'eventorganiser_delete_booking', 'my_callback_function', 10, 1 );
function my_callback_function( $booking_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
