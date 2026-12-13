# eventorganiser_metabox_after_core_fields (action)

<div class="eo-api-since">Since 3.1.0</div>
- **Located:** event-organiser/event-organiser-edit.php - line 346

Fires after EO's core event metabox fields have been rendered.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `\WP_Post` |  | Post object corresponding to the event currently being edited. |

## Changelog

| Version | Description |
| --- | --- |
| 3.1.0 |  |

## Example Usage

```
add_action( 'eventorganiser_metabox_after_core_fields', 'my_callback_function', 10, 1 );
function my_callback_function(  ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
