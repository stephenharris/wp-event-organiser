# eventorganiser_admin_fullcalendar_event (filter)

- **Located:** event-organiser/includes/event-organiser-ajax.php - line 530
- **Package:** admin-calendar

Filters the event before its sent to the admin calendar.

**Note:** As the calendar is cached, changes made using this filter
will not take effect immediately. You can clear the cache by
updating an event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $event | The event array. |
| `int` | $event\_id | The event's post ID. |
| `int` | $occurrence\_id | The event's occurrence ID. |

## Example Usage

```
add_filter( 'eventorganiser_admin_fullcalendar_event', 'my_callback_function', 10, 3 );
function my_callback_function( $event, $event_id, $occurrence_id ){

	//Change first value and return it
	return $event

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
