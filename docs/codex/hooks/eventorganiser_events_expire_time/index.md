# eventorganiser_events_expire_time (filter)

- **Located:** event-organiser/includes/event-organiser-register.php - line 491

Filters how long (in seconds) after an event as finished it should be considered expired.

If enabled in *Settings > Event Organiser > General*, expired events are trashed.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $time\_until\_expired | Time (in seconds) to wait after an event has finished. Defaults to 24 hours. |

## Example Usage

```
add_filter( 'eventorganiser_events_expire_time', 'my_callback_function', 10, 1 );
function my_callback_function( $time_until_expired ){

	//Change first value and return it
	return $time_until_expired

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
