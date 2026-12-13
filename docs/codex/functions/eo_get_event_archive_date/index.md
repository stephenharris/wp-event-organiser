# eo_get_event_archive_date

<div class="eo-api-since">Since 1.7</div>
```
eo_get_event_archive_date( $format = DATETIMEOBJ )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 223
- **Package:** template-functions

Returns formatted date of an event archive.

Returns the formatted date of an event archive. E.g. for date archives, returns that date,
for year archives returns 1st January of that year, for month archives 1st of that month.
The date is formatted according to `$format` via [eo\_format\_datetime()](../eo_format_datetime/)

```
<?php
 if( eo_is_event_archive('day') )
     //Viewing date archive: "Events: 3rd June 2013"
     echo __('Events: ','eventorganiser').' '.eo_get_event_archive_date('jS F Y');
 elseif( eo_is_event_archive('month') )
     //Viewing month archive: "Events: June 2013"
     echo __('Events: ','eventorganiser').' '.eo_get_event_archive_date('F Y');
  elseif( eo_is_event_archive('year') )
     //Viewing year archive: "Events: 2013"
     echo __('Events: ','eventorganiser').' '.eo_get_event_archive_date('Y');
  else
     _e('Events','eventorganiser');
  ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|\constant` | $format = DATETIMEOBJ | How to format the date, see <https://php.net/manual/en/function.date.php> or DATETIMEOBJ constant to return the datetime object. |

## Return value

| Type | Description |
| --- | --- |
| `string|\dateTime` | The formatted date |

## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

## Resources

- [Formatting dates](https://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
