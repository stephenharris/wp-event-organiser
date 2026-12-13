# eo_get_event_color

<div class="eo-api-since">Since 1.6</div>
```
eo_get_event_color( $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1006
- **Package:** event-functions

Returns the colour of a category associated with the event.

Applies the [eventorganiser\_event\_color](../../hooks/eventorganiser_event_color/) filter.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The colour of the category in HEX format |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_event_color` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
