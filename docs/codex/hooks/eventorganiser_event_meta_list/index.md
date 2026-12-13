# eventorganiser_event_meta_list (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1587
- **Package:** event-functions

Filters mark-up for the event details list.

The event details list is just a simple list containig details pertaining
to the event (venue, categories, tags) etc.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $html | The generated mark-up |
| `int` | $event\_id | Post ID of the event |

## Example Usage

```
add_filter( 'eventorganiser_event_meta_list', 'my_callback_function', 10, 2 );
function my_callback_function( $html, $event_id ){

	//Change first value and return it
	return $html

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
