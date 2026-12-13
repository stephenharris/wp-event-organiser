# eo_get_venue_thumbnail <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_get_venue_thumbnail( $venue_slug_or_id = null, $size = 'post-thumbnail', $attr = '' )
```

- **Located:** event-organiser-pro/includes/venue-functions.php - line 67
- **Package:** venue-functions

Retrieve venue thumbnail.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int|string` | $venue\_slug\_or\_id = null | Venue ID (int) or Slug (string) |
| `string` | $size = 'post-thumbnail' | Optional. Image size. Defaults to 'post-thumbnail' |
| `string|array` | $attr = '' | Optional. Query string or array of attributes |

## Return value

| Type | Description |
| --- | --- |
| `string` | HTML mark-up for thumbnail. |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
