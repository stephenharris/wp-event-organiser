# eo_get_event_classes

<div class="eo-api-since">Since 1.6</div>
```
eo_get_event_classes( $post_id, $occurrence_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1076
- **Package:** event-functions

Returns an array of classes associated with an event. Adds the following classes

- `eo-event-venue-[venue slug]` - if the event has a venue
  - `eo-event-cat-[category slug]` - for each event category the event belongs to.
  - `eo-event-[future|past|running]` - depending on occurrence

Applies filter [eventorganiser\_event\_classes](../../hooks/eventorganiser_event_classes/) so you can add/remove classes.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |
| `int` | $occurrence\_id | The occurrence ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of classes |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_event_classes` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
