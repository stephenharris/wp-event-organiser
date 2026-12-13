# eo_get_admin_email <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.5</div>
```
eo_get_admin_email()
```

- **Located:** event-organiser-pro/includes/utility-functions.php - line 245
- **Package:** utility-functions

Returns the email address for admin notifications.

This function acts as a holder for the filter: `eventorganiser_admin_email`. This
allows plugins to change the email to which booking notifications are sent.

## Return value

| Type | Description |
| --- | --- |
| `string` | Email use for admin notificatinos. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_admin_email` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.5 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
