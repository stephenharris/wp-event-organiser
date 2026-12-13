# eventorganiser_booking_ticket_reference (filter) <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.12.0</div>
- **Located:** event-organiser-pro/includes/booking-tickets.php - line 103
- **Package:** ticket-functions

Filters the ticket reference for the booking's ticket The ticket reference number is not used in any pratical way, it is purely asthetic: it appears in the e-mail sent to the bookee. It is intended to be any easy way to identify a ticket within a given booking. No gurantees or assumptions are made about the uniqueness of the reference number outside the boooking

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $ticket\_reference | Ticket reference number |
| `int` | $event\_ticket\_id | Ticket type ID |
| `int` | $booking\_id | ID of the booking the ticket belongs to |

## Changelog

| Version | Description |
| --- | --- |
| 1.12.0 |  |

## Example Usage

```
add_filter( 'eventorganiser_booking_ticket_reference', 'my_callback_function', 10, 3 );
function my_callback_function( $ticket_reference, $event_ticket_id, $booking_id ){

	//Change first value and return it
	return $ticket_reference

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
