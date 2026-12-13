# eventorganiser_get_next_occurrence (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 494
- **Package:** event-functions

Filters the value returned by `eo\_get\_next\_occurrence()`

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|\DateTime` | $formatted\_date | The DateTime object or formatted returned value (as determined by $format) |
| `\DateTime` | $next | The next date of this event as a DateTime object |
| `string` | $format | The format the date should be returned in |
| `int` | $post\_id | Post ID of the event |

## Example Usage

```
add_filter( 'eventorganiser_get_next_occurrence', 'my_callback_function', 10, 4 );
function my_callback_function( $formatted_date, $next, $format, $post_id ){

	//Change first value and return it
	return $formatted_date

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
