# eventorganiser_admin_cal_summary (filter)

- **Located:** event-organiser/includes/event-organiser-ajax.php - line 422
- **Package:** admin-calendar

Filters the summary of the event as it appears in the admin calendar's modal.

**Note:** As the calendar is cached, changes made using this filter
will not take effect immediately. You can clear the cache by
updating an event.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $summary | The event (admin) summary, |
| `int` | $event\_id | The event's post ID. |
| `int` | $occurrence\_id | The event's occurrence ID. |
| `\WP_Post` | $post | The event (post) object. |

## Example Usage

```
add_filter( 'eventorganiser_admin_cal_summary', 'my_callback_function', 10, 4 );
function my_callback_function( $summary, $event_id, $occurrence_id, $post ){

	//Change first value and return it
	return $summary

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
