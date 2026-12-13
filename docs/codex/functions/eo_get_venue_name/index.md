# eo_get_venue_name

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue_name( $venue_slug_or_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 173
- **Package:** venue-functions

Returns the name of the venue of an event.

If used without any arguments uses the venue of the current event.

Returns the name of a venue specified by it's slug or ID. If used inside the loop, it can return the name of the current post's venue. If specifying the venue by ID, **the ID must be an integer**.
This function behaves differently to [eo\_get\_venue\_slug()](../eo_get_venue_slug/) which takes the event ID, rather than venue ID or slug, as an optional argument.

### Examples

Inside the loop, you can output the current event's venue

```
<?php echo eo_get_venue_name(); ?>
```

To get the name of event with id 7, you can use `eo_get_venue` to obtain the venue ID of the event.

```
<?php
        $venue_id = eo_get_venue(7);
        $venue_name = eo_get_venue_name(%venue_id);
      ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int|string` | $venue\_slug\_or\_id = '' | The venue ID (as an integer) or slug (as a string). Uses venue of current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The name of the corresponding venue |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
