# eo_get_event_uid

<div class="eo-api-since">Since 2.1</div>
```
eo_get_event_uid( $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1799
- **Package:** event-functions

Returns a UID for an event

If the UID is not found it generates one based on event (post) ID, a timestamp, blog ID and server address.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID. If ommitted 'current event' is used |

## Return value

| Type | Description |
| --- | --- |
| `string` | The UID, or false if error. |

## Changelog

| Version | Description |
| --- | --- |
| 2.1 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
