# eo_get_venue_lng

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue_lng( $venue_slug_or_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 312
- **Package:** venue-functions

Returns the longitude co-ordinate of a venue.

If used with any arguments uses the venue of the current event.

Returns the longitude of a venue specified by it's slug or ID. When used without an argument it uses the event specified in the `global $post` (i.e. the current event in the Loop). If specifying the
specifying the venue by ID, **the ID must be an integer**.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int|string` | $venue\_slug\_or\_id = '' | The venue ID (as an integer) or slug (as a string). Uses venue of current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `float` | The longitude of the venue as a float. 0 If it doesn't exist. |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
