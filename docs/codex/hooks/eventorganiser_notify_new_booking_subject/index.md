# eventorganiser_notify_new_booking_subject (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 76
- **Package:** booking-functions

Filters the subject of the e-mail sent to the site admin when a booking is made

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $subject | The subject of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_notify_new_booking_subject', 'my_callback_function', 10, 2 );
function my_callback_function( $subject, $booking_id ){

	//Change first value and return it
	return $subject

};
```

## Related

- [eventorganiser\_notify\_new\_booking\_message](../eventorganiser_notify_new_booking_message/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
