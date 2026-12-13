# eventorganiser_fullcalendar_query (filter)

<div class="eo-api-since">Since 2.13.0</div>
- **Located:** event-organiser/includes/event-organiser-ajax.php - line 84
- **Package:** fullCalendar

Filters the query before it is sent to the calendar.

The returned $query array is used to generate the cache key. The `$query`
array can contain any keys supported by `eo_get_events()`, and so also

```
get_posts()
```

and `WP_Query()`.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $query | An query array (as given to `eo_get_events()`) |

## Changelog

| Version | Description |
| --- | --- |
| 2.13.0 |  |

## Example Usage

```
add_filter( 'eventorganiser_fullcalendar_query', 'my_callback_function', 10, 1 );
function my_callback_function( $query ){

	//Change first value and return it
	return $query

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
