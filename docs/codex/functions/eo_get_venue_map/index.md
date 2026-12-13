# eo_get_venue_map

<div class="eo-api-since">Since 1.6</div>
```
eo_get_venue_map( $venue_slug_or_id = '', $args = array() )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 720
- **Package:** venue-functions

Returns the mark-up for a Google map of the venue (and enqueues scripts).

Accepts an arguments array corresponding to the attributes supported by the shortcode.

### Examples

```
// Display map of two venues
  <?php echo eo_get_venue_map(array('london-eye','edinburgh-castle')); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `mixed` | $venue\_slug\_or\_id = '' | The venue ID as an integer. Or Slug as string. Uses venue of current event if empty. |
|  | $args = array() |  |

## Return value

| Type | Description |
| --- | --- |
| `string` | The markup of the map. False is no venue found. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_venue_tooltip` |  |
| `filter` | `eventorganiser_venue_marker` |  |
| `filter` | `eventorganiser_venue_map_options` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

## Resources

- [Changing the venue map icon](http://wp-event-organiser.com/blog/tutorial/changing-the-venue-map-icon/)
- [Examples of using eo\_get\_venue\_map()](http://www.stephenharris.info/2012/event-organiser-1-6-whats-new/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
