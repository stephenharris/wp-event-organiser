# eventorganiser_is_multi_event_organiser (filter)

<div class="eo-api-since">Since 2.7.5</div>
- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 1738
- **Package:** utility-functions

Filter whether the site has more than one user with published events.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `bool` | $is\_multi\_event\_organiser | Whether $is\_multi\_event\_organiser should evaluate as true. |

## Changelog

| Version | Description |
| --- | --- |
| 2.7.5 |  |

## Example Usage

```
add_filter( 'eventorganiser_is_multi_event_organiser', 'my_callback_function', 10, 1 );
function my_callback_function( $is_multi_event_organiser ){

	//Change first value and return it
	return $is_multi_event_organiser

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
