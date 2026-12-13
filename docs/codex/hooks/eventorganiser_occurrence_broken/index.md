# eventorganiser_occurrence_broken (action)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1784
- **Package:** event-functions

Triggered after an occurrence has been broken from an event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The ID of the original parent event |
| `int` | $occurrence\_id | The ID of the occurrence being broken |
| `int` | $new\_event\_id | The ID of the newly created event |

## Example Usage

```
add_action( 'eventorganiser_occurrence_broken', 'my_callback_function', 10, 3 );
function my_callback_function( $post_id, $occurrence_id, $new_event_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
