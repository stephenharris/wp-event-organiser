# eventorganiser_format_price (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/utility-functions.php - line 53
- **Package:** utility-functions

Filters the formatted price.

A formatted price will have either no, or 2 decimal places and may or
not may not have a currency symbol

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $formated\_price | The formatted price |
| `float` | $price | The value to be formatted |
| `bool` | $currency | True if a currency symbol should be included. False otherwise. |

## Example Usage

```
add_filter( 'eventorganiser_format_price', 'my_callback_function', 10, 3 );
function my_callback_function( $formated_price, $price, $currency ){

	//Change first value and return it
	return $formated_price

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
