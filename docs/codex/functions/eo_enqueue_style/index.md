# eo_enqueue_style

<div class="eo-api-since">Since 3.0.0</div>
```
eo_enqueue_style( $handle )
```

- **Located:** event-organiser/includes/event-organiser-templates.php - line 131
- **Package:** template-functions

Enqueues a stylesheet Respects the 'disable css' setting. It calls the `eventorganiser\_stylesheet\_{handle}` hook so that the handle can be mapped to another registered stylesheet

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $handle |  |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_stylesheet_handle_{$handle}` |  |

## Changelog

| Version | Description |
| --- | --- |
| 3.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
