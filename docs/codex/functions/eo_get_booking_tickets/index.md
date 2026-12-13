# eo_get_booking_tickets <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0.1</div>
```
eo_get_booking_tickets( $booking_ids, $group_tickets = true )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 172
- **Package:** ticket-functions

Get all purchased tickets by ID

The `$args` array allows you to group purchased tickets by the (event) ticket ID.

Each ticket is of the form

```
object{
           booking_ticket_id => [booking-ticket ID]
           booking_id => [booking ID]
           event_id => [Event (post) ID for which the ticket corresponds]
           occurrence_id => [Occurrence ID for which the ticket corresponds - 0 if booking for series]
           booking_id => [booking ID]
           ticket_id => [event-ticket (type) ID]
           ticket_name => [event-ticket name]
           ticket_reference => [booking-ticket reference number]
           ticket_price => [booking-ticket price]#

           ticket_quantity => [only when grouping tickets - #tickets of this type in booking]
     }
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_ids | Array of booking IDs to retrieve the tickets of |
| `boolean` | $group\_tickets = true | Whether to group tickets by ticket-type ID |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of booking ticket objects |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.1 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
