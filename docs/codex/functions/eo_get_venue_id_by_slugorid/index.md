# eo_get_venue_id_by_slugorid

<div class="eo-api-since">Since 1.6</div>
```
eo_get_venue_id_by_slugorid( $venue_slug_or_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 101
- **Package:** venue-functions

A utility function for getting the venue ID from a venue ID or slug.

Useful for when we don't know which is being passed to us, but we want the ID.
IDs **must** be cast as integers

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `mixed` | $venue\_slug\_or\_id = '' | The venue ID as an integer. Or Slug as string. Uses venue of current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `int` | The corresponding venue (event-venue term) ID or false if not found. |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
