# eventorganiser_venue_marker (filter)

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 808
- **Package:** venue-functions

Filters the url of the venue map marker. Set to `null` for default.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|null` | $icon | Url to the icon image. Null to use default. |
| `int` | $venue\_id | The ID of the venue. |
| `array` | $args | An array of map options. See documentation for `eo_get_venue_map()`. |

## Example Usage

```
add_filter( 'eventorganiser_venue_marker', 'my_callback_function', 10, 3 );
function my_callback_function( $icon, $venue_id, $args ){

	//Change first value and return it
	return $icon

};
```

## Resources

- [Custom venue markers](http://wp-event-organiser.com/extensions/event-organiser-venue-markers)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
