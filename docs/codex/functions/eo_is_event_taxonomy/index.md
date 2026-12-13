# eo_is_event_taxonomy

<div class="eo-api-since">Since 1.6</div>
```
eo_is_event_taxonomy( $query = false )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1154
- **Package:** event-functions

Checks if the query is for an event taxonomy.

When no $query is passed, acts as a simple wrapper for `is_tax()`.
More generally acts as a wrapper for `$query->is_tax()`.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $query = false | - The query to check. If not passed, uses the global $wp\_query; |

## Return value

| Type | Description |
| --- | --- |
| `bool` | True if query is for any event taxonomy (e.g. 'event-venue', 'event-category', 'event-tag'). |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
