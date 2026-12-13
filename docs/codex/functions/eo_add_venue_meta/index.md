# eo_add_venue_meta

<div class="eo-api-since">Since 1.5.0</div>
```
eo_add_venue_meta( $venue_id, $key, $value, $unique = false )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 898
- **Package:** venue-functions

Add meta data field to a venue

You should avoid the following 'core' keys:

- \_description
- \_address
- \_city
- \_state
- \_postcode
- \_country
- \_lat
- \_lng

It is **strongly** recommended that you prefix your keys with and underscore.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | Venue (term) ID. |
| `string` | $key | Metadata name. |
| `mixed` | $value | Metadata value. |
| `bool` | $unique = false | Optional, default is false. Whether the same key should not be added. |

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
