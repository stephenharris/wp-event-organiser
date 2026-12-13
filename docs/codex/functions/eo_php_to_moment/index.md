# eo_php_to_moment

<div class="eo-api-since">Since 3.0.0</div>
```
eo_php_to_moment( $phpformat )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 523
- **Package:** utility-functions

Converts php date format into Moment.js date format used for javascript.

**Please note that this function does not conver all tokens**

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $phpformat | Format according to <https://php.net/manual/en/function.date.php> |

## Return value

| Type | Description |
| --- | --- |
| `string` | The format translated to Moment.js format: momentjs.com/docs/#/displaying/format/ |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

## Resources

- [<a href="http://momentjs.com/docs/#/displaying/format/">http://momentjs.com/docs/#/displaying/format/</a>](http://momentjs.com/docs/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
