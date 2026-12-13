# eo_get_category_meta

<div class="eo-api-since">Since 1.3</div>
```
eo_get_category_meta( $term = '', $key = '' )
```

**Deprecated:** 3.0.0 Use [eo\_get\_category\_color()](../eo_get_category_color/)

- **Located:** event-organiser/includes/event-organiser-cpt.php - line 825

Retrieve a category term's colour.

This function has only every supported in the 'color' key, and will be removed
when WordPress core term meta is used in place of storing category data in the options table.

You should not use this function, but intead use [eo\_get\_category\_color()](../eo_get_category_color/)

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\term|\slug` | $term = '' | The event category term object, or slug. Can be empty to get colour of term being viewed. |
|  | $key = '' |  |

## Return value

| Type | Description |
| --- | --- |
| `string` | The event category colour in Hex format |

## Changelog

| Version | Description |
| --- | --- |
| 1.3 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
