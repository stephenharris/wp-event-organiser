# eventorganiser_pre_break_occurrence (action)

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1708
- **Package:** event-functions

Triggered before an occurrence is broken from an event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The ID of the original parent event |
| `int` | $occurrence\_id | The ID of the occurrence being broken |

## Example Usage

```
add_action( 'eventorganiser_pre_break_occurrence', 'my_callback_function', 10, 2 );
function my_callback_function( $post_id, $occurrence_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
