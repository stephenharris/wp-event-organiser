# eventorganiser_venue_deleted (action)

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 700
- **Package:** venue-functions

Triggered when a venue is deleted

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | The (term) ID of the venue. |

## Example Usage

```
add_action( 'eventorganiser_venue_deleted', 'my_callback_function', 10, 1 );
function my_callback_function( $venue_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
