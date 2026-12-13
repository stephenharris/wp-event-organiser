# eo_get_events_user_is_attending <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.2</div>
```
eo_get_events_user_is_attending( $user_id )
```

- **Located:** event-organiser-pro/includes/user-bookings.php - line 64
- **Package:** user-booking-functions

Get events all future events a user is attending

### Example

Get events the current user is attending:

```
$events = eo_get_events_user_is_attending( get_current_user_id() );
```

Or you can use [eo\_get\_events()](../eo_get_events/) directly. The above is identical to:

```
$events = eo_get_events(array(
            'posts_per_page'=>-1,
            'bookee_id' => get_current_user_id(),
            'post_type'=>'event',
            'supress_filters'=>false,
            'orderby'=> 'eventstart',
            'order'=> 'ASC',
            'showrepeats'=>1,
            'group_events_by'=>'',
            'event_start_after' => 'now'
8       ));
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $user\_id | The user ID |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of events the user is attending |

## Changelog

| Version | Description |
| --- | --- |
| 1.2 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
