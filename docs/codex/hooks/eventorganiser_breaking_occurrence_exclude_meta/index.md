# eventorganiser_breaking_occurrence_exclude_meta (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1758
- **Package:** event-functions

Filters an array of keys which should be ignored when breaking an occurrence.

When breaking an occurrence from an event a new event is made for
that occurrence. Meta data from the original event is copied across,
unless its meta key exists in the filtered array.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $ignore\_meta | Array of meta keys to be ignored |

## Example Usage

```
add_filter( 'eventorganiser_breaking_occurrence_exclude_meta', 'my_callback_function', 10, 1 );
function my_callback_function( $ignore_meta ){

	//Change first value and return it
	return $ignore_meta

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
