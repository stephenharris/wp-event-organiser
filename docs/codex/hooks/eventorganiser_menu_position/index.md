# eventorganiser_menu_position (filter)

- **Located:** event-organiser/includes/event-organiser-cpt.php - line 277

Filters the menu position.

This allows you to change where "Events" appears in the admin menu.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $menu\_position | Menu position. Defaults to 5. |

## Example Usage

```
add_filter( 'eventorganiser_menu_position', 'my_callback_function', 10, 1 );
function my_callback_function( $menu_position ){

	//Change first value and return it
	return $menu_position

};
```

## Resources

- [register\_post\_type codex.](https://codex.wordpress.org/Function_Reference/register_post_type)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
