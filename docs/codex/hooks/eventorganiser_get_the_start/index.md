# eventorganiser_get_the_start (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 256
- **Package:** event-functions

Filters the value returned by `eo\_get\_the\_start()`

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|\DateTime` | $formatted\_start | The DateTime object or formatted returned value (as determined by $format) |
| `\DateTime` | $start | The start date as a DateTime object |
| `string` | $format | The format the start date should be returned in |
| `int` | $post\_id | Post ID of the event |
| `int` | $occurrence\_id | The occurrence ID |

## Example Usage

```
add_filter( 'eventorganiser_get_the_start', 'my_callback_function', 10, 5 );
function my_callback_function( $formatted_start, $start, $format, $post_id, $occurrence_id ){

	//Change first value and return it
	return $formatted_start

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
