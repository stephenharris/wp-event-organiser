# eo_get_venue_meta

<div class="eo-api-since">Since 1.5.0</div>
```
eo_get_venue_meta( $venue_id, $key = '', $single = true )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 868
- **Package:** venue-functions

Retrieve post meta field for a venue.

This function returns the values of the venue meta with the specified key from the specified venue. (Specified by the venue ID - the taxonomy term ID).

### Examples

```
<?php $key_1_values = eo_get_venue_meta(76, 'key_1'); ?>
```

To retrieve only the first value of a given key:

```
<?php $key_1_value = eo_get_venue_meta(76, 'key_1', true); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | Venue (term) ID. |
| `string` | $key = '' | Optional. The meta key to retrieve. By default, returns data for all keys. |
| `bool` | $single = true | Whether to return a single value. |

## Return value

| Type | Description |
| --- | --- |
| `mixed` | Will be an array if $single is false. Will be value of meta data field if $single is true. |

## Changelog

| Version | Description |
| --- | --- |
| 1.5.0 |  |

## Resources

- [How to create custom fields for venues](http://wp-event-organiser.com/documentation/developers/venue-meta-data-and-metaboxes/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
