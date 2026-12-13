# eventorganiser_get_schedule_last (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 707
- **Package:** event-functions

Filters the value returned by `eo\_get\_schedule\_last()`

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|\DateTime` | $formatted\_date | The DateTime object or formatted returned value (as determined by $format) |
| `\DateTime` | $end | The **start** date of the last occurrence of this event as a DateTime object |
| `string` | $format | The format the date should be returned in |
| `int` | $post\_id | Post ID of the event |

## Example Usage

```
add_filter( 'eventorganiser_get_schedule_last', 'my_callback_function', 10, 4 );
function my_callback_function( $formatted_date, $end, $format, $post_id ){

	//Change first value and return it
	return $formatted_date

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
