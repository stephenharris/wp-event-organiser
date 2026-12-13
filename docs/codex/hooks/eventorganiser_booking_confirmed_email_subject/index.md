# eventorganiser_booking_confirmed_email_subject (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 243
- **Package:** booking-functions

Filters the subject of the e-mail sent to the bookee after a booking is confirmed

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $subject | The subject of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_booking_confirmed_email_subject', 'my_callback_function', 10, 2 );
function my_callback_function( $subject, $booking_id ){

	//Change first value and return it
	return $subject

};
```

## Related

- [eventorganiser\_booking\_confirmed\_email\_body](../eventorganiser_booking_confirmed_email_body/)
- [eventorganiser\_booking\_confirmed\_email\_headers](../eventorganiser_booking_confirmed_email_headers/)
- [eventorganiser\_booking\_confirmed\_email\_attachments](../eventorganiser_booking_confirmed_email_attachments/)
- [eventorganiser\_booking\_confirmed\_email\_template](../eventorganiser_booking_confirmed_email_template/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
