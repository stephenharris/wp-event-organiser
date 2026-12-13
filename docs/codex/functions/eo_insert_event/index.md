# eo_insert_event

<div class="eo-api-since">Since 1.5</div>
```
eo_insert_event( $post_data = array(), $event_data = array() )
```

- **Located:** event-organiser/includes/event.php - line 191
- **Package:** event-functions

This functions inserts a post of event type, with data given in the $post\_data and event data given in $event\_data. Returns the post ID.

Triggers [eventorganiser\_save\_event](../../hooks/eventorganiser_save_event/) passing event (post) ID

The event data array can contain

- `schedule` => (custom | once | daily | weekly | monthly | yearly) -- specifies the recurrence pattern
- `schedule_meta` =>
  - For monthly schedules,
    - (string) BYMONTHDAY=XX to repeat on XXth day of month, e.g. BYMONTHDAY=01 to repeat on the first of every month.
    - (string) BYDAY=ND. N= 1|2|3|4|-1 (first, second, third, fourth, last). D is day of week SU|MO|TU|WE|TH|FR|SA. E.g. BYDAY=2TU (repeat on second tuesday)
  - For weekly schedules,
    - (array) Days to repeat on: (SU,MO,TU,WE,TH,FR,SA). e.g. set to array('SU','TU') to repeat on Tuesdays & Sundays.
    - Can be left blank to repeat weekly from the start date.
- `frequency` => (int) positive integer, sets frequency of recurrence (every 2 days, or every 3 days etc)
- `all_day` => 1 if its an all day event, 0 if not
- `start` => start date (of first occurrence) as a datetime object
- `end` => end date (of first occurrence) as a datetime object
- `until` => **START** date of last occurrence (or upper-bound thereof) as a datetime object
- `schedule_last` => Alias of until. Deprecated 2.13.0, use until.
- `number_occurrences` => Instead of specifying `until` you can specify the number of occurrence a recurring event should have.
  This is only used if `until` is not, and for daily, weekly, monthly or yearly recurring events.
- `include` => array of datetime objects to include in the schedule
- `exclude` => array of datetime objects to exclude in the schedule

### Example

The following example creates an event which starts on the 3rd December 2012 15:00 and ends on the 4th December 15:00 and repeats every 4 days until the 25th December (So the last occurrence actually ends on the 23rd).

```
$event_data = array(
     'start'     => new DateTime('2012-12-03 15:00', eo_get_blog_timezone() ),
     'end'       => new DateTime('2012-12-04 15:00', eo_get_blog_timezone() ),
     'until'     => new DateTime('2012-12-25 15:00', eo_get_blog_timezone() ),
     'frequency' => 4,
     'all_day'   => 0,
     'schedule'  => 'daily',
   );
    $post_data = array(
     'post_title'=>'The Event Title',
     'post_content'=>'My event content',
   );

   $e = eo_insert_event($post_data,$event_data);
```

### Tutorial

See this [tutorial](http://www.stephenharris.info/2012/front-end-event-posting/) or [this Gist](https://gist.github.com/3867194) on front-end event posting.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $post\_data = array() | array of data to be used by wp\_insert\_post. |
| `array` | $event\_data = array() | array of event data |

## Return value

| Type | Description |
| --- | --- |
| `int` | the post ID of the updated event |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_save_event` |  |
| `action` | `eventorganiser_created_event` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.5 |  |

## Resources

- [Tutorial on front-end event posting](http://www.stephenharris.info/2012/front-end-event-posting/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
