# eventorganiser_venue_tooltip (filter)

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 798
- **Package:** venue-functions

Filters the tooltip content for a venue.

### Example

//Adds a link to the venue page to the tooltip
add\_filter( 'eventorganiser\_venue\_tooltip', 'my\_venue\_tooltip\_content\_link\_to\_venue', 10, 2 );
function my\_venue\_tooltip\_content\_link\_to\_venue( $description, $venue\_id ){
$description .= sprintf('

[Visit the venue page!](http://codex.wp-event-organiser.com/%s)

', eo\_get\_venue\_link($venue\_id));
return $description;
}

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $tooltip\_content | The HTML content for the venue tooltip. |
| `int` | $venue\_id | The ID of the venue. |
| `array` | $args | An array of map options. See documentation for `eo_get_venue_map()`. |

## Example Usage

```
add_filter( 'eventorganiser_venue_tooltip', 'my_callback_function', 10, 3 );
function my_callback_function( $tooltip_content, $venue_id, $args ){

	//Change first value and return it
	return $tooltip_content

};
```

## Resources

- [Add upcoming events to the the tooltip](https://gist.github.com/stephenharris/4988307)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
