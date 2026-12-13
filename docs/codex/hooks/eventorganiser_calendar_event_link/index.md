# eventorganiser_calendar_event_link (filter)

- **Located:** event-organiser/includes/event-organiser-ajax.php - line 153
- **Package:** fullCalendar

Filters the link to the event's page on the admin calendar.

**Note:** As the calendar is cached, changes made using this filter
will not take effect immediately. You can clear the cache by
updating an event.

### Example

```
//Remove link if from calendar if event has no content
add_filter('eventorganiser_calendar_event_link','myprefix_maybe_no_calendar_link',10,3);
function myprefix_maybe_no_calendar_link( $link, $event_id, $occurrence_id ){
    $the_post = get_post($post_id);
    if( empty($the_post-&gt;post_content) ){
        return false;
    }
    return $link;
}
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $link | The url the event points to on the calendar. |
| `int` | $event\_id | The event's post ID. |
| `int` | $occurrence\_id | The event's occurrence ID. |

## Example Usage

```
add_filter( 'eventorganiser_calendar_event_link', 'my_callback_function', 10, 3 );
function my_callback_function( $link, $event_id, $occurrence_id ){

	//Change first value and return it
	return $link

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
