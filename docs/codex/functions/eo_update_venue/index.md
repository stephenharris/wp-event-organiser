# eo_update_venue

<div class="eo-api-since">Since 1.4.0</div>
```
eo_update_venue( $venue_id, $args = array() )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 526
- **Package:** venue-functions

Updates new venue in the database.

Calls wp\_insert\_term() to update the taxonomy term
Updates venue meta data to database (for 'core' meta keys)
The $args is an array - the same as that accepted by [wp\_update\_term()](https://codex.wordpress.org/Function_Reference/wp_update_term)
The $args array can also accept the following keys:

- description
- address
- city
- state
- postcode
- country
- latitude
- longitude

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | The Term ID of the venue to update |
| `array` | $args = array() | Array as accepted by wp\_update\_term and including the 'core' metadata |

## Return value

| Type | Description |
| --- | --- |
| `array|\WP_Error` | Array of term ID and term-taxonomy ID or a WP\_Error on error |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_save_venue` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.4.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
