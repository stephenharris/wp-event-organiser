# eventorganiser_save_event (action)

- **Located:** event-organiser/event-organiser-edit.php - line 415

Triggered after an event has been updated.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The ID of the event |

## Example Usage

```
add_action( 'eventorganiser_save_event', 'my_callback_function', 10, 1 );
function my_callback_function( $post_id ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
