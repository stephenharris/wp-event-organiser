# eventorganiser_get_the_future_occurrences_of (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 913
- **Package:** event-functions

Filters the value returned by `eo\_get\_the\_future\_occurrences\_of()`

The filtered value is an array of occurrences. Each occurrence is an array with 'start' and 'end' key.
Both of these hold a DateTime object (for the start and end of that occurrence respecitvely).

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $occurrences | Future occurrences of this event |
| `int` | $post\_id | Post ID of the event |

## Example Usage

```
add_filter( 'eventorganiser_get_the_future_occurrences_of', 'my_callback_function', 10, 2 );
function my_callback_function( $occurrences, $post_id ){

	//Change first value and return it
	return $occurrences

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
