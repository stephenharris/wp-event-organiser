# eventorganiser_notify_confirmed_booking_subject (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 343
- **Package:** booking-functions

Filters the subject of the notification e-mail sent to the site admin after a booking is confirmed

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $subject | The subject of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_notify_confirmed_booking_subject', 'my_callback_function', 10, 2 );
function my_callback_function( $subject, $booking_id ){

	//Change first value and return it
	return $subject

};
```

## Related

- [eventorganiser\_notify\_confirmed\_booking\_message](../eventorganiser_notify_confirmed_booking_message/)
- [eventorganiser\_booking\_notification\_email](../eventorganiser_booking_notification_email/)
- [eventorganiser\_admin\_email](../eventorganiser_admin_email/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
