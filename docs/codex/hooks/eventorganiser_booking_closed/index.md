# eventorganiser_booking_closed (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/templates/eo-booking-form.php - line 26

Filters the message displayed when the event has finished

By default this is "

Bookings are no longer available for this event

"

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $message | HTML mark-up for the message displayed. |

## Example Usage

```
add_filter( 'eventorganiser_booking_closed', 'my_callback_function', 10, 1 );
function my_callback_function( $message ){

	//Change first value and return it
	return $message

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
