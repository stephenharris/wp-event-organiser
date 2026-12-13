# eventorganiser_pre_event_content (filter)

- **Located:** event-organiser/includes/event-organiser-templates.php - line 330
- **Package:** template-functions

Filters the event details automatically appended to the event's content when single-event.php is not present in the theme.

If template handling is enabled and the theme does not have `single-event.php`
template, Event Organiser uses `the_content` filter to add prepend the content
with event details. This filter allows you to change the prepended details.

Unless you have a good reason, it's strongly recommended to change the templates
rather than use this filter.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $event\_details | The event details to be added. |
| `string` | $content | The original event content |

## Example Usage

```
add_filter( 'eventorganiser_pre_event_content', 'my_callback_function', 10, 2 );
function my_callback_function( $event_details, $content ){

	//Change first value and return it
	return $event_details

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
