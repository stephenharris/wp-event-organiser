# eventorganiser_ical_description (filter)

- **Located:** event-organiser/templates/ical.php - line 128

Filters the description of the event as it appears in the iCal feed.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $description | The event description |

## Example Usage

```
add_filter( 'eventorganiser_ical_description', 'my_callback_function', 10, 1 );
function my_callback_function( $description ){

	//Change first value and return it
	return $description

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
