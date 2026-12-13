# eventorganiser_register_taxonomy_event-category (filter)

- **Located:** event-organiser/includes/event-organiser-cpt.php - line 142

Filters the event category taxonomy properties.

Allows you to change the properties and labels of the event category taxonomy. You can
return `false` to prevent the taxonomy from registering. All labels include those
supported by `register_taxonomy()`, as well as additional strings:

- view\_all\_items - Used in drop-down filters for categories

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array|bool` | $event\_category\_args | Settings passed to `register_taxonomy()` in the third argument. Does not register the taxonomy if set to false. |

## Example Usage

```
add_filter( 'eventorganiser_register_taxonomy_event-category', 'my_callback_function', 10, 1 );
function my_callback_function( $event_category_args ){

	//Change first value and return it
	return $event_category_args

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
