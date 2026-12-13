# eventorganiser_booking_confirmed_email_headers (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 276
- **Package:** booking-functions

Filters the headers of the e-mail sent to the bookee after a booking is confirmed

This filters the headers which by default set the reply-to and from e-mail (both set to the
site admin). You can use this filter, for example, to set Cc and Bcc

```
add_filter( 'eventorganiser_booking_confirmed_email_headers', function( $headers, $booking_id ) {
    $headers[] = 'Bcc: Joe Bloggs <jbloggs@example.com>';
    return $headers;
}, 10, 2 );
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $headers | The headers of the e-mail. |
| `int` | $booking\_id | The ID of the booking this e-mail is for |

## Example Usage

```
add_filter( 'eventorganiser_booking_confirmed_email_headers', 'my_callback_function', 10, 2 );
function my_callback_function( $headers, $booking_id ){

	//Change first value and return it
	return $headers

};
```

## Related

- [eventorganiser\_booking\_confirmed\_email\_body](../eventorganiser_booking_confirmed_email_body/)
- [eventorganiser\_booking\_confirmed\_email\_subject](../eventorganiser_booking_confirmed_email_subject/)
- [eventorganiser\_booking\_confirmed\_email\_attachments](../eventorganiser_booking_confirmed_email_attachments/)
- [eventorganiser\_booking\_confirmed\_email\_template](../eventorganiser_booking_confirmed_email_template/)

## Resources

- [<a href="https://developer.wordpress.org/reference/functions/wp\_mail/">https://developer.wordpress.org/reference/functions/wp\_mail/</a>](https://developer.wordpress.org/reference/functions/wp_mail/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
