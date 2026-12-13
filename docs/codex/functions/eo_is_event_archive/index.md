# eo_is_event_archive

<div class="eo-api-since">Since 1.7</div>
```
eo_is_event_archive( $type = false )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 168
- **Package:** template-functions

Whether an event archive is being viewed

By specifying the type of archive ( e.g. 'day', 'month' or 'year'), we can check if its
a day, month or year archive. By default, it will just return `is_post_type_archive('event')`

You can get the date of the archive via [eo\_get\_event\_archive\_date()](../eo_get_event_archive_date/)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $type = false | The type archive. 'day', 'month', or 'year' |

## Return value

| Type | Description |
| --- | --- |
| `bool` | Whether an event archive is being viewed, where type is specified, if its an event archive of that type. |

## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
