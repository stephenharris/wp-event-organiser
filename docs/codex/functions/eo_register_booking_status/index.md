# eo_register_booking_status <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.6.0</div>
```
eo_register_booking_status( $status, $args = array() )
```

- **Located:** event-organiser-pro/includes/booking-status.php - line 45
- **Package:** booking-status

Register a booking status. Do not use before init.

Optional `$args` contents:

- **label** - A name for the booking status. Defaults to `$status`.
- **label\_count** - The text to display on the admin screen (or you won't see your status count). Array should be in the same format as \_n\_noop() output.
- **include\_in\_confirmed** - Whether bookings of this status should be considered 'confirmed'.
- **reserve\_spaces** - Whether tickets in this booking should be reserved, preventing another user purchasing the ticket.
- **show\_in\_admin\_all\_list** - Whether to include bookings in the admin bookings view. Defaults to true.
- **show\_in\_admin\_status\_list** - Show in the list of statuses with post counts at the top of the edit
  listings, e.g. All (12) | Confirmed (9) | Pending (1) | My Custom Status (2) ...
- **public** - Whether bookings of this status should be shown in the front end of the site. Defaults to false.

Please note that even if `include_in_confirmed` is set to `true`, confirmation e-mails are only sent
when the booking has status 'confirmed'.

### Example

```
function register_my_deposit_paid_status(){
   eo_register_booking_status( 'deposit-paid', array(
       'label'                => 'Deposit paid',
       'label_count'          => _n_noop( 'Deposit Paid <span class="count">(%s)</span>', 'Deposit Paid <span class="count">(%s)</span>'),
       'reserve_spaces'       => true,
       'reserve_spaces'       => true,
       'include_in_confirmed' => false,
       'public'               => true,
   ));
}
add_action( 'init', 'register_my_deposit_paid_status' );
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $status | Identifier the status. |
| `array` | $args = array() | See above description. |

## Changelog

| Version | Description |
| --- | --- |
| 1.6.0 |  |

## Related

- register\_post\_status

## Resources

- [<code>register\_post\_status()</code>](http://codex.wordpress.org/Function_Reference/register_post_status)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
