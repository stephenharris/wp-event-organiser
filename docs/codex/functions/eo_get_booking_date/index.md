# eo_get_booking_date <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.1</div>
```
eo_get_booking_date( $booking_id, $format = '' )
```

- **Located:** event-organiser-pro/includes/bookings.php - line 192
- **Package:** booking-functions

Gets the date on which the booking was made and format according to `$format`,

If `$format` is not provided, `get_option('date_format')` is used instead

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $booking\_id | The ID of the booking |
| `string` | $format = '' | How to format the date, see <http://php.net/manual/en/function.date.php> or DATETIMEOBJ constant to return the datetime object. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted date on which the booking was made |

## Changelog

| Version | Description |
| --- | --- |
| 1.1 |  |

## Resources

- [PHP Date](http://php.net/manual/en/function.date.php)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
