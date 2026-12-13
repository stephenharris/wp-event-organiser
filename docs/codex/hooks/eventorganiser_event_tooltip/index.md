# eventorganiser_event_tooltip (filter)

- **Located:** event-organiser/includes/event-organiser-ajax.php - line 197
- **Package:** fullCalendar

Filters the description of the event as it appears on the calendar tooltip.

**Note:** As the calendar is cached, changes made using this filter
will not take effect immediately. You can clear the cache by
updating an event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $description | The event's tooltip description. |
| `int` | $event\_id | The event's post ID. |
| `int` | $occurrence\_id | The event's occurrence ID. |
| `\WP_Post` | $post | The event (post) object. |

## Example Usage

```
add_filter( 'eventorganiser_event_tooltip', 'my_callback_function', 10, 4 );
function my_callback_function( $description, $event_id, $occurrence_id, $post ){

	//Change first value and return it
	return $description

};
```

## Resources

- [Including venue name in tooltip.](https://gist.github.com/stephenh1988/4040699)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
