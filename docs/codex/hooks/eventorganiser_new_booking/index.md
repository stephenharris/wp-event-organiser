# eventorganiser_new_booking (action) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/bookings.php - line 133
- **Package:** booking-functions

Fired after a booking is \*\*created\*\*.

The booking will not have been confirmed yet, but you can retrieve any booking
meta data collected from the booking form

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` |  | The booking's ID |
| `array` |  | Array passed to {@see eo\_insert\_booking()} |

## Example Usage

```
add_action( 'eventorganiser_new_booking', 'my_callback_function', 10, 2 );
function my_callback_function( ,  ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
