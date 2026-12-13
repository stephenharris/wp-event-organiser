# eventorganiser_booking_notification_email (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/utility-functions.php - line 299
- **Package:** utility-functions

Filter the emails to which booking notifications (for site admins) are sent

**Important:** Filters an array of emails, not a string as filtered by [eventorganiser\_admin\_email](../eventorganiser_admin_email/).
This allows you to send booking notifications to multiple email addresses.

```
function my_booking_notification_email( $emails, $booking_id ){
   //Get the event ID and organiser ID
   $event_id = eo_get_booking_meta( $booking_id, 'event_id' );
   $organiser_id = get_post_field( 'post_author', $event_id );
   $user_obj = get_userdata( $organiser_id );
   //If the user exists, add their email to notify both organiser and admin
   if( $user_obj ){
      $emails[] = $user_obj->user_email;
   }
   return $emails;
}
add_filter( 'eventorganiser_booking_notification_email', 'my_booking_notification_email', 10, 2 )
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` |  | List of emails to send the notification to. Defaults to {@see eo\_get\_admin\_email()} |

## Example Usage

```
add_filter( 'eventorganiser_booking_notification_email', 'my_callback_function', 10, 1 );
function my_callback_function(  ){

	//Change first value and return it
	return 

};
```

## Resources

- [<a href="http://docs.wp-event-organiser.com/bookings/notification-emails/">http://docs.wp-event-organiser.com/bookings/notification-emails/</a>](http://docs.wp-event-organiser.com/bookings/notification-emails/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
