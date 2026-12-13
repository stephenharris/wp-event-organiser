# eo_get_booking_event_start_date <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.1</div>
```
eo_get_booking_event_start_date( $booking_id, $format = '' )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 225
- **Package:** booking-functions

Gets the start date of the event being booked. If tickets are sold 'by series' then it get's the start date of the first occurrence of that.

If `$format` is not provided, `get_option('date_format')` is used instead

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | The ID of the booking |
| `string` | $format = '' | How to format the date, see <http://php.net/manual/en/function.date.php> or DATETIMEOBJ constant to return the datetime object. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted date of the event the booking is for |

## Changelog

| Version | Description |
| --- | --- |
| 1.1 |  |

## Resources

- [PHP Date](http://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
