# eo_register_style

<div class="eo-api-since">Since 3.0.0</div>
```
eo_register_style( $handle, $src, $deps = array(), $ver = false, $media = 'all' )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 118
- **Package:** template-functions

A wrapper for wp\_enqueue\_style(). Filters the stylesheet url so themes can replace a stylesheet with their own.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $handle | Name of the stylesheet. |
| `string|bool` | $src | Path to the stylesheet from the WordPress root directory. Example: '/css/mystyle.css'. |
| `array` | $deps = array() | An array of registered style handles this stylesheet depends on. Default empty array. |
| `string|bool` | $ver = false | String specifying the stylesheet version number. Used to ensure that the correct version is sent to the client regardless of caching. Default 'false'. Accepts 'false', 'null', or 'string'. |
| `string` | $media = 'all' | Optional. The media for which this stylesheet has been defined. Default 'all'. Accepts 'all', 'aural', 'braille', 'handheld', 'projection', 'print', 'screen', 'tty', or 'tv'. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_stylesheet_src` |  |
| `filter` | `eventorganiser_stylesheet_src_{$handle}` |  |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
