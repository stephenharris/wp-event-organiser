# eo_get_event_venue_feed

<div class="eo-api-since">Since 2.2</div>
```
eo_get_event_venue_feed( $venue_slug_or_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1224
- **Package:** event-functions

Retrieves the permalink for the ICAL event feed for a venue. A simple wrapper for `get\_term\_feed\_link()`.

If you pass an integer this is assumed to be the term ID of the category. If you pass a string it
assumed to be the slug.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|int` | $venue\_slug\_or\_id | Category ID as an **integer**, or slug as a **string** |

## Return value

| Type | Description |
| --- | --- |
| `string` | The link to the ICAL event category feed. |

## Changelog

| Version | Description |
| --- | --- |
| 2.2 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
