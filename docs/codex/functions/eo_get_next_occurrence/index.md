# eo_get_next_occurrence

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_next_occurrence( $format = 'd-m-Y', $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 478
- **Package:** event-date-functions

Gets the formated date of next occurrence of an event

### Examples

Inside the loop, you can output the start date of the next occurrence of the current event.

```
<?php $next = eo_get_next_occurrence( 'jS M Y' ); ?>
```

Print the start date of the next occurrence of event with id 7

```
<?php echo eo_get_next_occurrence( 'jS M Y', 7 ); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $format = 'd-m-Y' | The format to use, using PHP Date format |
| `int` | $post\_id | The event (post) ID, |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted date or false if no date exists |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_get_next_occurrence` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
