# eo_delete_event_occurrences

<div class="eo-api-since">Since 1.5</div>
```
eo_delete_event_occurrences( $event_id, $occurrence_ids = false )
```

- **Located:** event-organiser/includes/event.php - line 297
- **Package:** event-functions

Deletes all occurrences for an event (removes them from the eo\_events table).

Triggers eventorganiser\_delete\_event (this action is used to break the caches).

This function does not update any of the event schedule details.
**Don't call this unless you know what you're doing**.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $event\_id |  |
| `int|array` | $occurrence\_ids = false | Occurrence ID (or array of IDs) for specificaly occurrences to delete. If empty/false, deletes all. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_delete_event_occurrences` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.5 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
