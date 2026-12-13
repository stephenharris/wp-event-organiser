# eo_get_event_tickets <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_get_event_tickets( $post_id, $occurrence_ids )
```

- **Located:** event-organiser-pro/includes/tickets.php - line 35
- **Package:** ticket-functions

Retrieve a list of tickets for this event

Can be used inside the loop by not specifying the event (post) ID. The spaces indicates the number
of spaces the ticket was *created* with - not how many remaining. For remaining tickets see
eo\_get\_the\_occurrences\_tickets()

Returns an array of tickets of the form

```
ticket ID => array(
              name => [Ticket Name]
              spaces => [How Many Spaces this ticket was *created* with]
              price => [The ticket price]
              occurrence_ids => [Array of occurrence IDs corresponding to the dates this ticket is available]
              mid => [Ticket ID (meta table ID)]
              to => [DateTime when ticket is valid till / null if indefinite]
              from => [DateTime when ticket is valid from / null if indefinite]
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

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_get_event_tickets` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

## Related

- has\_meta()

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
