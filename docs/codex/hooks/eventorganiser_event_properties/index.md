# eventorganiser_event_properties (filter)

- **Located:** event-organiser/includes/event-organiser-cpt.php - line 311

Filters the settings used in `register\_post\_type()` for event post type.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $args | Settings passed to `register_post_type()` in the second argument. |

## Example Usage

```
add_filter( 'eventorganiser_event_properties', 'my_callback_function', 10, 1 );
function my_callback_function( $args ){

	//Change first value and return it
	return $args

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
