# eo_get_template_part

<div class="eo-api-since">Since 1.7</div>
```
eo_get_template_part( $slug, $name = null )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 27
- **Package:** template-functions

Load a template part into a template

Identical to get\_template\_part() except that it uses [eo\_locate\_template()](../eo_locate_template/)
instead of locate\_template().

Makes it easy for a theme to reuse sections of code in a easy to overload way
for child themes. Looks for and includes templates {$slug}-{$name}.php

You may include the same template part multiple times.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $slug | The slug name for the generic template. |
| `string` | $name = null | The name of the specialised template. |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
