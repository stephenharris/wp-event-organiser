# eo_login_by_email <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.2</div>
```
eo_login_by_email( $email, $user_password, $remember = false )
```

- **Located:** event-organiser-pro/includes/utility-functions.php - line 150
- **Package:** utility-functions

Logs a user in using an e-mail and a password. Optional specify to 'remember' the user.

Gets user's username from their e-mail via `get_user_by()`, and signs them in via

```
wp_signon()
```

.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $email | The user's e-mail |
| `string` | $user\_password | The user's password |
| `boolean` | $remember = false | Whether to remember the user |

## Return value

| Type | Description |
| --- | --- |
| `\WP_User|\WP_Error` | Either WP\_Error on failure, or WP\_User on success. |

## Changelog

| Version | Description |
| --- | --- |
| 1.2 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
