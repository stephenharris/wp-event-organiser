# eo_delete_venue_meta

<div class="eo-api-since">Since 1.5.0</div>
```
eo_delete_venue_meta( $venue_id, $key, $value = '', $delete_all = false )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 951
- **Package:** venue-functions

Remove metadata matching criteria from a venue.

You can match based on the key, or key and value. Removing based on key and
value, will keep from removing duplicate metadata with the same key. It also
allows removing all metadata matching key, if needed.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | Venue (term) ID. |
| `string` | $key | Metadata name. |
| `mixed` | $value = '' | Optional. Metadata value. |
|  | $delete\_all = false |  |

## Return value

| Type | Description |
| --- | --- |
| `bool` | False for failure. True for success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.5.0 |  |

## Resources

- [How to create custom fields for venues](http://wp-event-organiser.com/documentation/developers/venue-meta-data-and-metaboxes/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
