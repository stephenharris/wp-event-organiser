# eo_get_event_search_form <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.7</div>
```
eo_get_event_search_form( $args = array() )
```

- **Located:** event-organiser-pro/includes/functions.php - line 639
- **Package:** general-functions

Displays an event search form, the results of which is displayed on the 'events' page.

The `$args` array can specify

- **echo** - whether the generated HTML should be printed (default: true )
- **filters** - array of strings indicating the filters to use
  (default 'event\_venue', 'event\_category', 'date')

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $args = array() | An array to set the 'echo' and 'filters' properties |

## Return value

| Type | Description |
| --- | --- |
| `string` | The HTML generated for the booking form |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
