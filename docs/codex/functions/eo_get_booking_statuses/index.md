# eo_get_booking_statuses <span class="eo-chip eo-chip-pro">Pro</span>

```
eo_get_booking_statuses( $args = array(), $output = false, $operator = 'and' )
```

- **Located:** event-organiser-pro/includes/booking-status.php - line 125
- **Package:** booking-status

Get a list of all registered booking status objects.

You can optionally provide conditions to filter by with `$args` and `$operator`.

```
$output
```

allows to toggle whether names or objects (default) are returned.

### Example

Return a list of status names which are to be included in the 'All' filter on
the booings admin page.

```
$statues_in_list = eo_get_booking_statuses( array( 'show_in_admin_all_list' => true ), 'names', 'and' ) )
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $args = array() | An array of key => value arguments to match against the booking status objects. |
| `string` | $output = false | The type of output to return, either 'names' or 'objects'. 'objects' is the default. |
| `string` | $operator = 'and' | The logical operation to perform. 'or' means only one element from the array needs to match; 'and' means all elements must match. The default is 'and'. |

## Return value

| Type | Description |
| --- | --- |
| `array` | A list of booking status names or objects |

## Related

- [eo\_register\_booking\_status](../eo_register_booking_status/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
