# eventorganiser_trim_excerpt (filter)

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 785
- **Package:** utility-functions

Filter the event's trimmed excerpt string.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $text | The trimmed text. |
| `string` | $raw\_excerpt | The text prior to trimming. |

## Example Usage

```
add_filter( 'eventorganiser_trim_excerpt', 'my_callback_function', 10, 2 );
function my_callback_function( $text, $raw_excerpt ){

	//Change first value and return it
	return $text

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
