# eventorganiser_format_datetime (filter)

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 75
- **Package:** utility-functions

Filters the formatted date (DateTime object).

Formats should be specified using [php date format standards](https://php.net/manual/en/function.date.php).

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $formatted\_datetime | The formatted date. |
| `string` | $format | The format in which the date should be returned. |
| `string` | $datetime | The provided DateTime object |

## Example Usage

```
add_filter( 'eventorganiser_format_datetime', 'my_callback_function', 10, 3 );
function my_callback_function( $formatted_datetime, $format, $datetime ){

	//Change first value and return it
	return $formatted_datetime

};
```

## Resources

- [PHP date formatting standard](https://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
