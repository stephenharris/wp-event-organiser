# eventorganiser_stylesheet_handle_{$handle} (filter)

- **Located:** event-organiser/includes/event-organiser-templates.php - line 149
- **Package:** template-functions

Filters the handle for a stylesheet

This can be used to swap a stylesheet for another one. While you can deregister a handle
and re-register it with a different source, this also allow multiple handles to be mapped
to one 'common' styelsheet. This is useful for themes that wish to amalgamate a stylesheet
into it's style.css.

**This is currently only used with front-end stylsheets**

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $handle | The stylesheet handle |

## Example Usage

```
add_filter( 'eventorganiser_stylesheet_handle_{$handle}', 'my_callback_function', 10, 1 );
function my_callback_function( $handle ){

	//Change first value and return it
	return $handle

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
