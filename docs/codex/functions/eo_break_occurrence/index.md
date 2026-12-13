# eo_break_occurrence

```
eo_break_occurrence( $post_id, $occurrence_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 1696
- **Package:** event-functions

Break a specified occurrence from an event

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $post\_id | The event (post) ID |
| `int` | $occurrence\_id | The occurrence ID |

## Return value

| Type | Description |
| --- | --- |
| `int|\WP_Error` | The new event (post) ID or a WP\_Error on error |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_pre_break_occurrence` |  |
| `filter` | `eventorganiser_breaking_occurrence_exclude_meta` |  |
| `action` | `eventorganiser_occurrence_broken` |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
