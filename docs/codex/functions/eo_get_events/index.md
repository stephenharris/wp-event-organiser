# eo_get_events

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_events( $args = array() )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 96
- **Package:** event-query-functions

Retrieve list of events matching criteria.

This function is a wrapper for get\_posts(). **As such parameters from get\_posts() and [`WP_Query`](https://codex.wordpress.org/Class_Reference/WP_Query) can also be used**.
Their default values are as indicated by the relevant codex page unless specified below.
You can also use get\_posts() and [`WP_Query`](https://codex.wordpress.org/Class_Reference/WP_Query) instead to retrieve events.

The `$args` array can include the following.

- **event\_start\_before** - default: `null` Events that start before the given date
- **event\_end\_before** - default: `null` Events that end before the given date
- **event\_start\_after** - default: `null` Events that start before the given date
- **event\_end\_after** - default: `null`. Events that end after the given date. This argument, and those above expect dates in **Y-m-d** format or [relative dates](http://docs.wp-event-organiser.com/querying-events/date-formats/).
- **ondate** - Events that start on this specific date given as a string in YYYY-MM-DD format or [relative format](http://docs.wp-event-organiser.com/querying-events/date-formats/). default: `null`
- **numberposts** - default is `-1` (all events)
- **orderby** - default is `eventstart`. You can also have `eventend`.
- **showpastevents** - default is `true` (it's recommended to use `event_start_after=today` or `event_end_after=today` instead)
- **event-category** - the slug of an event category. Get events for this category
- **event-venue** - the slug of an event venue. Get events for this venue
- **event-tag** - the slug of an event venue. Get events for this tag
- **group\_events\_by** - If set to 'series', only the first matching occurrence of a recurring event is returned.
- **bookee\_id** - (int) ID of user to retrieve events for which the user is attending

Additional values are also permitted for 'orderby' parameter

- **eventstart** - Order by event start date.
- **eventend** - Order by event end date.

For more complex event/venue queries you can use tax\_query or venue\_query ( <http://wp-event-organiser.com/pro-features/event-venue-queries/> ).

If you use `get_posts()` or `WP_Query` instead then you should ensure the following:

- **post\_type** - is set to 'event'
- **suppress\_filters** - is set to false

### Example

```
<?php
      $events = eo_get_events(array(
              'numberposts'=>5,
              'event_start_after'=>'today',
              'showpastevents'=>true,//Will be deprecated, but set it to true to play it safe.
         ));

       if($events):
          echo '<ul>';
          foreach ($events as $event):
               //Check if all day, set format accordingly
               $format = ( eo_is_all_day($event->ID) ? get_option('date_format') : get_option('date_format').' '.get_option('time_format') );
               printf(
                  '<li><a href="%s"> %s </a> on %s </li>',
                  get_permalink($event->ID),
                  get_the_title($event->ID),
                  eo_get_the_start( $format, $event->ID, $event->occurrence_id )
               );
          endforeach;
          echo '</ul>';
       endif;
      ?>
```

As previously noted, function uses WordPress' built-in get\_posts and all arguments available to get\_posts are available to this function. This allows for potentially complex queries.
For instance, to get the next 5 events which aren't in the category with slug 'comedy':

```
$events = eo_get_events(array(
                    'numberposts'=>3,
                    'tax_query'=>array( array(
                         'taxonomy'=>'event-category',
                         'operator' => 'NOT IN',
                         'field'=>'slug',
                         'terms'=>array('comedy')
                         ))
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $args = array() | Event query arguments. |

## Return value

| Type | Description |
| --- | --- |
| `array` | An array of event (post) objects. Like get\_posts. In case of failure it returns null. |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

## Resources

- [List up-coming events](https://gist.github.com/4165380)
- [Adds up-coming events in the venue tooltip](https://gist.github.com/4190351)
- [Using relative dates in event queries](http://docs.wp-event-organiser.com/querying-events/date-formats/)
- [Retrieving events with <code>WP\_Query</code>](http://wp-event-organiser.com/forums/topic/retrieving-events-using-wp_query/)
- [Event-Venue queries](http://wp-event-organiser.com/pro-features/event-venue-queries/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
