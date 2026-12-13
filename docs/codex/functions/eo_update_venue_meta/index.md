# eo_update_venue_meta

<div class="eo-api-since">Since 1.5.0</div>
```
eo_update_venue_meta( $venue_id, $key, $value, $prev_value = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 932
- **Package:** venue-functions

Update venue meta field based on venue (term) ID.

Use the $prev\_value parameter to differentiate between meta fields with the
same key and venue ID. This may be used in place of [eo\_add\_venue\_meta()](../eo_add_venue_meta/) function. The first thing this function will do is make sure that `$meta_key` already exists on `$venue_id`. If it does not, `add_post_meta($venue_id, $meta_key, $meta_value)` is called instead and its result is returned. Returns meta\_id if the meta doesn't exist, otherwise returns true on success and false on failure.

If the meta field for the venue does not exist, it will be added.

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
| `string` | $key | Metadata key. |
| `mixed` | $value | Metadata value. |
| `mixed` | $prev\_value = '' | Optional. Previous value to check before removing. |

## Return value

| Type | Description |
| --- | --- |
| `bool` | False on failure, true if success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.5.0 |  |

## Resources

- [How to create custom fields for venues](http://wp-event-organiser.com/documentation/developers/venue-meta-data-and-metaboxes/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
