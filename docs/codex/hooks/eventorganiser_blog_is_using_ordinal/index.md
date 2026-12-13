# eventorganiser_blog_is_using_ordinal (filter)

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 1523
- **Package:** utility-functions

Filters whether your site's date format uses the date suffix 'S'

This is used to determine whether not to format some dates in the admin
with an ordinal suffix.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `bool` | $use\_ordinal | Is the site's time format option using 12 hour or 24 hour time. |

## Example Usage

```
add_filter( 'eventorganiser_blog_is_using_ordinal', 'my_callback_function', 10, 1 );
function my_callback_function( $use_ordinal ){

	//Change first value and return it
	return $use_ordinal

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
