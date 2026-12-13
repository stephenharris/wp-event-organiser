# eo_get_remaining_tickets_count <span class="eo-chip eo-chip-pro">Pro</span>

```
eo_get_remaining_tickets_count( $event_id, $occurrence_id = null )
```

- **Located:** event-organiser-pro/includes/booking-tickets.php - line 411
- **Package:** ticket-functions

Get the number of tickets available for an event.

If you are selling tickets for entire event series (i.e. not by date) then you should not specify an occurrence ID.
If you are selling tickets by date then you should specify the occurrence for which you want
the number of remaining tickets.

If there are tickets which are **not yet on sale**, these are not counted.

### Example

The following example - for booking by series - displays the number of tickets remaining.

```
//In your single-event.php template:
$remaining = eo_get_remaining_tickets_count( get_the_ID() );
if( $remaining > 1 ){
    printf( 'Hurry, only %d tickets remaining', $remaining );
}elseif( $remaining == 1 ){
     echo 'Only one ticket remaining!';
}else{
     echo 'Sorry, there are not tickets available';
}
```

The following example - for booking by dates - displays a list of dates which fewer than 5 tickets

```
$future_occurrences = eo_get_the_future_occurrences_of( get_the_ID() );
if( $future_occurrences ){
    echo '<ul>';
    foreach( $future_occurrences as $occurrence_id => $dates ){
          $remaining = eo_get_remaining_tickets_count( get_the_ID(), $occurrence_id );
          if( $remaining < 5 ){
               printf( '<li> %s (Tickets remaining: %d)</li>', eo_format_datetime( $dates['start'], 'jS F' ), $remaining );
          }
    }
    echo '</ul>';
}
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $event\_id | Event ID |
| `int` | $occurrence\_id = null | Occurrence ID. Use only when selling tickets by date |

## Return value

| Type | Description |
| --- | --- |
| `int` | The number of tickets *currently* available |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
