# eventorganiser_delete_event_occurrences (action)

- **Located:** event-organiser/includes/event.php - line 326
- **Package:** event-functions

Triggers just before the specified occurrences for the event are deleted.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id | The (post) ID of the event of which we're deleting occurrences. |
| `array|false` | $occurrence\_ids | An array of occurrences to be delete. If `false`, all occurrences are to be removed. |

## Example Usage

```
add_action( 'eventorganiser_delete_event_occurrences', 'my_callback_function', 10, 2 );
function my_callback_function( $event_id, $occurrence_ids ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
