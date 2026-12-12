# Overview

Events are ‘post types’ of type ‘event’. This means you can use the usual [`WP_Query`](http://codex.wordpress.org/Class_Reference/WP_Query) or [`get_posts()`](http://codex.wordpress.org/Template_Tags/get_posts) to query events. There are two things to remember when using them:

- You must set `post_type` to `event`.
- When using [`get_posts()`](http://codex.wordpress.org/Template_Tags/get_posts) you must set `suppress_filters` to `false`

You can also use [`eo_get_events()`](http://codex.wp-event-organiser.com/function-eo_get_events.html). This function is identical to [`get_posts()`](http://codex.wordpress.org/Template_Tags/get_posts) – and both accept the same arguments as [`WP_Query`](http://codex.wordpress.org/Class_Reference/WP_Query). In short you can use any one of those three methods and they all accept the ‘usual’ parameters, as well additional event-specific queries listed below.

[`eo_get_events()`](http://codex.wp-event-organiser.com/function-eo_get_events.html) uses different default values (detailed [here](http://codex.wp-event-organiser.com/function-eo_get_events.html)) and is the recommended method to use. Additional parametres include:

### Date queries

Date query arguments (except `showpastevents`) expect dates in **Y-m-d** format (e.g. `2013-12-24` ) or [relative date format](../relative-date-formats/index.md)

- **event\_start\_before** – default: `null` Events that start before the given date
- **event\_end\_before** – default: `null` Events that end before the given date
- **event\_start\_after** – default: `null` Events that start after the given date
- **event\_end\_after** – default: `null`. Events that end after the given date.
- **ondate** – Events that start on this specific date
- **showpastevents** – default is `true` (it’s recommended to use `event_start_after=today` or `event_end_after=today` instead)

### Category / Tag / Venue queries

- **event-category** – the slug of an event category. Get events for this category
- **event-venue** – the slug of an event venue. Get events for this venue
- **event-tag** – the slug of an event tag. Get events for this tag
- **venue\_query** – get events with venues matching this venue query (see [Querying Venues](../querying-venues/index.md) and [Getting Events via Venue Queries](../getting-events-via-venue-queries/index.md)).

### Bookee queries

- **bookee\_id** – (int) ID of user to retrieve events for which the user is attending

### Ordering events

Additional values are also permitted for ‘orderby’ parameter

- **eventstart** – Order by event start date.
- **eventend** – Order by event end date.
- **proxmity** – Order by proximity to a given point (requires a `venue_query`, see [Querying Venues](../querying-venues/index.md) and [Getting Events via Venue Queries](../getting-events-via-venue-queries/index.md))

## Example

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
                    eo_get_the_start($format, $event->ID,null,$event->occurrence_id)
               );
          endforeach;
          echo '</ul>';
     endif;
 ?>
```
