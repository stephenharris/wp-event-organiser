# eventorganiser_notify_new_booking_message (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 64
- **Package:** booking-functions

Filters the body of the e-mail sent to the site admin when a booking is made If the option is enabled, this e-mail is sent to the site admin after a booking is made (regardless of whether payment is confirmed)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $message | The body of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_notify_new_booking_message', 'my_callback_function', 10, 2 );
function my_callback_function( $message, $booking_id ){

	//Change first value and return it
	return $message

};
```

## Related

- [eventorganiser\_notify\_new\_booking\_subject](../eventorganiser_notify_new_booking_subject/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
