# eo_locate_template

<div class="eo-api-since">Since 1.7</div>
```
eo_locate_template( $template_names, $load = false, $require_once = true )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 60
- **Package:** template-functions

Retrieve the name of the highest priority template file that exists.

Searches the child theme first, then the parent theme before checking the plug-in templates folder.
So parent themes can override the default plug-in templates, and child themes can over-ride both.

Behaves almost identically to `locate_template()`

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|array` | $template\_names | Template file(s) to search for, in order. |
| `bool` | $load = false | If true the template file will be loaded if it is found. |
| `bool` | $require\_once = true | Whether to require\_once or require. Default true. Has no effect if $load is false. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The template filename if one is located. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_template_stack` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.7 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
