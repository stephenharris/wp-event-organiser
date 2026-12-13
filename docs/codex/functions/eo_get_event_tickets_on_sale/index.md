# eo_get_event_tickets_on_sale <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.4</div>
```
eo_get_event_tickets_on_sale( $post_id, $occurrence_ids )
```

- **Located:** event-organiser-pro/includes/tickets.php - line 129
- **Package:** ticket-functions

Retrieve a list of tickets for this event which are currently on sale.

Arguments are identical to [eo\_get\_event\_tickets()](../eo_get_event_tickets/)

Returns an array of tickets of the form

```
ticket ID => array(
              name => [Ticket Name]
              spaces => [How Many Spaces this ticket was *created* with]
              price => [The ticket price]
              occurrence_ids => [Array of occurrence IDs corresponding to the dates this ticket is available]
              mid => [Ticket ID (meta table ID)]
              to => [DateTime when ticket is valid till / false if indefinite]
              from => [DateTime when ticket is valid from / false if indefinite]
     )
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The Event (post) ID |
|  | $occurrence\_ids |  |

## Return value

| Type | Description |
| --- | --- |
| `array` | An array of tickets |

## Changelog

| Version | Description |
| --- | --- |
| 1.4 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
