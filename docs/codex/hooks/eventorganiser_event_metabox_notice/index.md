# eventorganiser_event_metabox_notice (filter)

- **Located:** event-organiser/event-organiser-edit.php - line 93

Filters the notice at the top of the event details metabox.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $notices | The message text. |
| `\WP_Post` | $post | The corresponding event (post). |

## Example Usage

```
add_filter( 'eventorganiser_event_metabox_notice', 'my_callback_function', 10, 2 );
function my_callback_function( $notices, $post ){

	//Change first value and return it
	return $notices

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
