# eo_insert_venue

<div class="eo-api-since">Since 1.4.0</div>
```
eo_insert_venue( $name, $args = array() )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 604
- **Package:** venue-functions

Adds a new venue to the database.

Calls wp\_insert\_term() to create the taxonomy term
Adds venue meta data to database (for 'core' meta keys)

The $args is an array - the same as that accepted by [wp\_update\_term()](https://codex.wordpresss.org/Function_Reference/wp_update_term)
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
| `string` | $name | the venue to insert |
| `array` | $args = array() | Array as accepted by wp\_update\_term and including the 'core' metadata |

## Return value

| Type | Description |
| --- | --- |
| `array|\WP_Error` | Array of term ID and term-taxonomy ID or a WP\_Error on error |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_pre_insert_venue` |  |
| `action` | `eventorganiser_insert_venue` |  |
| `action` | `eventorganiser_save_venue` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.4.0 |  |

## Resources

- [wp\_insert\_term()](https://codex.wordpress.org/Function_Reference/wp_insert_term)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
