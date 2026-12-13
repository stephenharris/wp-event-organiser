# eo_the_start

<div class="eo-api-since">Since 1.0.0</div>
```
eo_the_start( $format = 'd-m-Y', $post_id, $occurrence_id, $deprecated )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 348
- **Package:** event-date-functions

Echos the start date of occurrence of event

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $format = 'd-m-Y' | String of format as accepted by PHP date |
| `int` | $post\_id | Post ID of the event |
| `int` | $occurrence\_id | The occurrence ID |
| `int` | $deprecated | Deprecated, use the third argument. |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 | Third argument repurposed for the occurrence ID. Fourth argument can still be used, but discouraged. |
| 1.5.6 | Third argument deprecated, use fourth argument to pass occurrence ID. |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
