# eventorganiser_transition_booking_status (action) <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking-actions.php - line 146
- **Package:** booking-functions

Triggered when a booking changes status Default statuses are 'new', 'pending', 'confirmed' and 'cancelled'.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $new\_status | The booking's new status |
| `string` | $old\_status | The booking's previous status |
| `string` | $post | The WP\_Post (eo\_booking type) booking |

## Example Usage

```
add_action( 'eventorganiser_transition_booking_status', 'my_callback_function', 10, 3 );
function my_callback_function( $new_status, $old_status, $post ){

	//Do something

};
```

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
