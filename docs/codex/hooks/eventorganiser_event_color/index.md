# eventorganiser_event_color (filter)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1034
- **Package:** event-functions

Filters the colour associated with an event

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $color | Event colour in HEX format |
| `int` | $post\_id | The event (post) ID |

## Example Usage

```
add_filter( 'eventorganiser_event_color', 'my_callback_function', 10, 2 );
function my_callback_function( $color, $post_id ){

	//Change first value and return it
	return $color

};
```

## Resources

- [<a href="https://wordpress.org/support/topic/plugin-event-organiser-color-code-for-venues-instead-of-categories">https://wordpress.org/support/topic/plugin-event-organiser-color-code-for-venues-instead-of-categories</a>](https://wordpress.org/support/topic/plugin-event-organiser-color-code-for-venues-instead-of-categories)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
