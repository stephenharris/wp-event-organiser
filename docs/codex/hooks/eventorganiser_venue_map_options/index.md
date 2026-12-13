# eventorganiser_venue_map_options (filter)

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 836
- **Package:** venue-functions

Filters the tooltip content for a venue.

### Example

//Styles your google map
add\_filter( 'eventorganiser\_venue\_map\_options', 'style\_my\_google\_map', 10 );
function style\_my\_google\_map( $map\_args ){
$map\_args['styles'] = {set styles};;
return $map\_args;
}

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $map | Array of map properties, including the key 'location' (array of locations) height, width, zoom and styles. |

## Example Usage

```
add_filter( 'eventorganiser_venue_map_options', 'my_callback_function', 10, 1 );
function my_callback_function( $map ){

	//Change first value and return it
	return $map

};
```

## Resources

- [<a href="https://developers.google.com/maps/documentation/javascript/styling#styling\_the\_default\_map">https://developers.google.com/maps/documentation/javascript/styling#styling\_the\_default\_map</a>](https://developers.google.com/maps/documentation/javascript/styling)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
