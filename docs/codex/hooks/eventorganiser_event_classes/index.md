# eventorganiser_event_classes (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1135
- **Package:** event-functions

Filters an array of classes for specified event (occurrence)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $event\_classes | An array of class pertaining to this occurrence |
| `int` | $post\_id | The ID of the event |
| `\into` | $occurrence\_id | The ID of the occurrence |

## Example Usage

```
add_filter( 'eventorganiser_event_classes', 'my_callback_function', 10, 3 );
function my_callback_function( $event_classes, $post_id, $occurrence_id ){

	//Change first value and return it
	return $event_classes

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
