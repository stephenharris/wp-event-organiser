# eo_get_venue_by

<div class="eo-api-since">Since 1.6</div>
```
eo_get_venue_by( $field, $value, $output = OBJECT, $filter = 'raw' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 144
- **Package:** venue-functions

Get all venue data from database by venue field and data. This acts as a simple wrapper for `get\_term\_by()`

Warning: `$value` is not escaped for 'name' `$field`. You must do it yourself, if required.

If `$value` does not exist for that `$field`, the return value will be false other the term will be returned.

### Example

Get the venue ID by slug (A better way is to use [eo\_get\_venue\_id\_by\_slugorid()](../eo_get_venue_id_by_slugorid/)

```
$venue = eo_get_venue_by('slug','my-venue-slug');
    if( $venue )
         $venue_id = (int) $venue->term_id;
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $field | Either 'slug', 'name', or 'id' |
| `string|int` | $value | Search for this term value |
| `string` | $output = OBJECT | Constant OBJECT, ARRAY\_A, or ARRAY\_N |
| `string` | $filter = 'raw' | Optional, default is raw or no WordPress defined filter will applied. |

## Return value

| Type | Description |
| --- | --- |
| `mixed` | Term Row from database. Will return false if $taxonomy does not exist or $term was not found. |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
