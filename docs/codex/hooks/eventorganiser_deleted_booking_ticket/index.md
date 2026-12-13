# eventorganiser_deleted_booking_ticket (action) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 62
- **Package:** ticket-functions

Triggered immediately after a ticket in a booking is deleted.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ticket\_id | The ID of the booking's ticket |
| `int` | $booking\_id | The ID of the booking the ticket belongs to |

## Example Usage

```
add_action( 'eventorganiser_deleted_booking_ticket', 'my_callback_function', 10, 2 );
function my_callback_function( $booking_ticket_id, $booking_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
