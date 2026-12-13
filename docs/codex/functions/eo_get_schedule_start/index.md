# eo_get_schedule_start

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_schedule_start( $format = 'd-m-Y', $post_id )
```

- **Located:** event-organiser/includes/event-organiser-event-functions.php - line 642
- **Package:** event-date-functions

Returns the formated date of first occurrence of an event

### Examples

Inside the loop, you can output the first start date of event

```
<?php echo 'This event will first start on ' . eo_get_schedule_start( 'jS M Y' ); ?>
```

Print the first start date of the event with id 7

```
<?php echo eo_get_schedule_start( 'jS M Y', 7 ); ?>
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $format = 'd-m-Y' | the format to use, using PHP Date format |
| `int` | $post\_id | The event (post) ID. Uses current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted date |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_get_schedule_start` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
