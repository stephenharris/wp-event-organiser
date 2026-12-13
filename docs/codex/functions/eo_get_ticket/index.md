# eo_get_ticket <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_get_ticket( $ticket_id )
```

- **Located:** event-organiser-pro/includes/tickets.php - line 157
- **Package:** ticket-functions

Retrieve a specific event ticket by ID

Returns a ticket of the form

```
ticket ID => array(
              name => [Ticket Name]
              spaces => [How Many Spaces this ticket was *created* with]
              price => [The ticket price]
              occurrence_ids => [Array of occurrence IDs corresponding to the dates this ticket is available]
     )
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $ticket\_id | The ticket ID |

## Return value

| Type | Description |
| --- | --- |
| `array` | An array of tickets |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
