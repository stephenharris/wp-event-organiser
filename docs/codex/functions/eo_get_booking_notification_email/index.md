# eo_get_booking_notification_email <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.5</div>
```
eo_get_booking_notification_email( $booking_id )
```

- **Located:** event-organiser-pro/includes/utility-functions.php - line 273
- **Package:** utility-functions

Returns the email address for admin notifications for a specific booking.

This function acts as a holder for the filter: `eventorganiser_booking_notification_email`. This
allows plugins to change the email to which booking notifications are sent, on a per booking (and
so per event basis).

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
|  | $booking\_id |  |

## Return value

| Type | Description |
| --- | --- |
| `\arrays` | Emails use for booking notificatinos. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_booking_notification_email` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.5 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
