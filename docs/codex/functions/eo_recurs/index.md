# eo_recurs

<div class="eo-api-since">Since 1.0.0</div>
```
eo_recurs( $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 752
- **Package:** event-functions

Returns true if event recurs or false if it is a one time event.

### Examples

Display a different message depending on whether the event recurs or not, inside the loop.

```
<?php if( eo_recurs() ){
                 echo 'This event recurs';
           }else{
                 echo 'This event is a one-time event';
           }
      ?>
```

Outside the loop, for event with ID 7:

```
<?php if( eo_recurs(7) ){
                 echo 'This event recurs';
           }else{
                 echo 'This event is a one-time event';
           }
      ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `bool` | true if event a recurring event |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
