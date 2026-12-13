# eventorganiser_register_taxonomy_event-venue (filter)

- **Located:** event-organiser/includes/event-organiser-cpt.php - line 88

Filters the event venue taxonomy properties.

Allows you to change the properties and labels of the event venue taxonomy. You can
return `false` to prevent the taxonomy from registering. All labels include those
supported by `register_taxonomy()`, as well as additional strings:

- venue\_location - Venue location metabox title
- view\_all\_items - Used in drop-down filters for venues
- singular\_name\_colon - Same as singular\_name but with a colon.
- no\_item - Venue selection, when opting no to select a venue for the event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array|bool` | $event\_venue\_args | Settings passed to `register_taxonomy()` in the third argument. Does not register the taxonomy if set to false. |

## Example Usage

```
add_filter( 'eventorganiser_register_taxonomy_event-venue', 'my_callback_function', 10, 1 );
function my_callback_function( $event_venue_args ){

	//Change first value and return it
	return $event_venue_args

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
