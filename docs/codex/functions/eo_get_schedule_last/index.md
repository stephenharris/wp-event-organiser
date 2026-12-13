# eo_get_schedule_last

<div class="eo-api-since">Since 1.4.0</div>
```
eo_get_schedule_last( $format = 'd-m-Y', $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 694
- **Package:** event-date-functions

Returns the formated date of the last occurrence of an event

### Examples

Inside the loop, you can output the last start date of event

```
<?php echo 'This event will run for the last time on ' . eo_get_schedule_last( 'jS M Y' ); ?>
```

Print the last start date of the event with id 7

```
<?php echo eo_get_schedule_last( 'jS M Y', 7 ); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $format = 'd-m-Y' | The format to use, using PHP Date format |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted date |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_get_schedule_last` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.4.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
