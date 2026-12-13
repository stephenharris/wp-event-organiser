# eo_get_events_feed

<div class="eo-api-since">Since 1.6</div>
```
eo_get_events_feed()
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1187
- **Package:** event-functions

Retrieves the permalink for the ICAL event feed. A simple wrapper for `get\_feed\_link()`.

Retrieve the permalink for the events feed. The returned link is the url with which visitors can subscribe
to your events. Visiting the url directly will prompt a download an ICAL file of your events. The events feed
includes only **public** events (draft, private and trashed events are not included).

## Return value

| Type | Description |
| --- | --- |
| `string` | The link to the ICAL event feed.. |

## Changelog

| Version | Description |
| --- | --- |
| 1.6 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
