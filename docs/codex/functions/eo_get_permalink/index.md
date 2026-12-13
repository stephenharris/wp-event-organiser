# eo_get_permalink

<div class="eo-api-since">Since 2.13</div>
```
eo_get_permalink( $event_id = false, $occurrence_id = false )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1608
- **Package:** event-functions

A helper function which can replace get\_permalinks() to be occurrence-aware

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id = false | The event ID. Uses current event if not provided. |
| `int` | $occurrence\_id = false | The occurrence ID. Uses current event if not provided. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The event permalink |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_get_permalink` |  |

## Changelog

| Version | Description |
| --- | --- |
| 2.13 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
