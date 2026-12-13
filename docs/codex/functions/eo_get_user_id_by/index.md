# eo_get_user_id_by

<div class="eo-api-since">Since 2.12.0</div>
```
eo_get_user_id_by( $field, $value )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 1775
- **Package:** utility-functions

Wrapper for get\_user\_by(). Returns the user ID instead of the object.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $field | The field to retrieve the user with. id | slug | email | login |
| `int|string` | $value | A value for $field. A user ID, slug, email address, or login name. |

## Return value

| Type | Description |
| --- | --- |
| `int` | The ID of the user. 0 on failure. |

## Changelog

| Version | Description |
| --- | --- |
| 2.12.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
