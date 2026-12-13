# eo_get_venue_slug

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue_slug( $event_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 70
- **Package:** venue-functions

Returns the slug of the venue of an event.

When used without an argument it uses the event specified in the global $post (e.g. current event in the loop).
Can be used inside the loop to output the venue id of the current event.

### Examples

Inside the loop, you can output the current event's venue

```
<?php echo eo_get_venue_slug(); ?>
```

Get the last start date of event with id 7

```
<?php $venue_slug = eo_get_venue_slug(7); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $event\_id = '' |  |

## Return value

| Type | Description |
| --- | --- |
| `int` | The corresponding venue (event-venue term) slug |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
