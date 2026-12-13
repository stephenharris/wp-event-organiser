# EO_Booking_Storage <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/booking/class-storage.php - line 3

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $ticket_storage, $bookee_storage )` |
| `public` | [#](./) `store_booking( $booking, $form )` TODO transaction ID, gateway |
| `private` | [#](./) `insert_new_booking( $booking )` |
| `private` | [#](./) `store_bookable( $booking_id, $bookable )` |
| `private` | [#](./) `get_booking_cpt_data( $booking )` |
| `public` | [#](./) `store_booking_tickets( $booking )` |
| `private` | [#](./) `insert_booking_form_data( $booking_id, $form )` |
| `private` | [#](./) `update_booking( $booking )` |
| `public` | [#](./) `store_booking_bookee( $booking )` |
| `public` | [#](./) `delete_booking( $booking )` |
| `public` | [#](./) `restore_booking_status( $booking )` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `private` | $ticket\_storage |  |
| `private` | $bookee\_storage |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
