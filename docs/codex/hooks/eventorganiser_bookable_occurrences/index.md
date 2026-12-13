# eventorganiser_bookable_occurrences (filter) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 696
- **Package:** ticket-functions

Filters the occurrences which are 'bookable' for a given event

'Bookable' is irrespective of whether an occurrence is fully booked, or even has any tickets.
It means, assuming there are available tickets, which dates of the given event should
be available for bookings 'now'.

By default all future occurrences are 'bookable', but you could, for instance, opt to
end bookings early:

```
add_filter( 'eventorganiser_bookable_occurrences', function( $bookable, $event_id ) {
    $next_week = new DateTime( '+7 days', eo_get_blog_timezone() );
    foreach( $bookable as $occurrence_id => $occurrence ) {
        //Bookings close 1 week before event starts
        if ( $next_week > $occurrence['start'] ) {
            unset( $bookable[$occurrence_id] );
        }
    }
    return $bookable;
}, 10, 2 );
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $future | An array of occurrences ( array with 'start' and 'end' ) keys. Defaults: to {@see eo\_get\_the\_future\_occurrences\_of()} |
| `int` | $event\_id | ID of the event for which we want 'bookable' occurence IDs |

## Example Usage

```
add_filter( 'eventorganiser_bookable_occurrences', 'my_callback_function', 10, 2 );
function my_callback_function( $future, $event_id ){

	//Change first value and return it
	return $future

};
```

## Resources

- [<a href="http://wp-event-organiser.com/forums/topic/booking-ticket-dates/">http://wp-event-organiser.com/forums/topic/booking-ticket-dates/</a>](http://wp-event-organiser.com/forums/topic/booking-ticket-dates/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
