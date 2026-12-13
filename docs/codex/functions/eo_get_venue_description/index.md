# eo_get_venue_description

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue_description( $venue_slug_or_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 222
- **Package:** venue-functions

Returns the description of the description of an event.

If used with any arguments uses the venue of the current event.

Returns the description of a venue specified by it's slug or ID. When used without an argument it uses the event specified in the `global $post` (i.e. the current event in the Loop). If specifying the
venue by ID, **the ID must be an integer**.

### Example

```
<?php
    $event_id = 7;
    $venue_id = eo_get_venue( $event_id );
    echo eo_get_venue_description( $venue_id );

    //The following displays the description for the venue with **ID** '12'
    echo eo_get_venue_description( 12 );

    //The following displays the description for the venue with **slug** '12'
    echo eo_get_venue_description( '12' );
    ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int|string` | $venue\_slug\_or\_id = '' | The venue ID (as an integer) or slug (as a string). Uses venue of current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The description. of the corresponding venue |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

## Related

- `eo\_venue\_description()`

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
