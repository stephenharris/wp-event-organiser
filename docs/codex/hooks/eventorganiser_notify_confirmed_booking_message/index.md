# eventorganiser_notify_confirmed_booking_message (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 330
- **Package:** booking-functions

Filters the body of the notification e-mail sent to the site admin after a booking is confirmed

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $message | The body of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_notify_confirmed_booking_message', 'my_callback_function', 10, 2 );
function my_callback_function( $message, $booking_id ){

	//Change first value and return it
	return $message

};
```

## Related

- [eventorganiser\_notify\_confirmed\_booking\_subject](../eventorganiser_notify_confirmed_booking_subject/)
- [eventorganiser\_booking\_notification\_email](../eventorganiser_booking_notification_email/)
- [eventorganiser\_admin\_email](../eventorganiser_admin_email/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
