# eventorganiser_admin_email (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/utility-functions.php - line 258
- **Package:** utility-functions

Filter the site admin's email for Event Organiser

Currently this email is only used for booking notifications, but it may in the future
be used for other purposes. So if you only want to change the email for booking
notifications, or if you want to set the notification email differently for each booking
or event see [eventorganiser\_booking\_notification\_email](../eventorganiser_booking_notification_email/)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` |  | E-mail associated with person actings as events administrator. |

## Example Usage

```
add_filter( 'eventorganiser_admin_email', 'my_callback_function', 10, 1 );
function my_callback_function(  ){

	//Change first value and return it
	return 

};
```

## Resources

- [<a href="http://docs.wp-event-organiser.com/bookings/notification-emails/">http://docs.wp-event-organiser.com/bookings/notification-emails/</a>](http://docs.wp-event-organiser.com/bookings/notification-emails/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
