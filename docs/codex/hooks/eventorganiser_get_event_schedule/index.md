# eventorganiser_get_event_schedule (filter)

- **Located:** event-organiser/includes/event.php - line 579
- **Package:** event-functions

Filters the schedule metadata for an event (as returned by `eo\_get\_event\_schedule()`.

See documentation on `eo_get_event_schedule()` for more details.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $event\_details | Details of the event's dates and recurrence pattern |
| `int` | $post\_id | The ID of the event |

## Example Usage

```
add_filter( 'eventorganiser_get_event_schedule', 'my_callback_function', 10, 2 );
function my_callback_function( $event_details, $post_id ){

	//Change first value and return it
	return $event_details

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
