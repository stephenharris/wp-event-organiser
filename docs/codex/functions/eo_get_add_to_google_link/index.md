# eo_get_add_to_google_link

<div class="eo-api-since">Since 2.3</div>
```
eo_get_add_to_google_link( $event_id, $occurrence_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1256
- **Package:** event-functions

Returns a the url which adds a particular occurrence of an event to a google calendar.

Returns an url which adds a particular occurrence of an event to a Google calendar. This function can only be used inside the loop.
An entire series cannot be added to a Google calendar - however users can subscribe to your events. Please note that, unlike
subscribing to events, changes made to an event will not be reflected on an event added to the Google calendar.

### Examples

Add a 'add this event to Google' link:

```
<?php
     //Inside the loop
     $url = eo_get_add_to_google_link();
     echo '<a href="'.esc_url($url).'"> Add to Google </a>';
     ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $event\_id |  |
| `int` | $occurrence\_id | The occurrence ID. |

## Return value

| Type | Description |
| --- | --- |
| `string` | Url which adds event to a google calendar |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 2.3 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
