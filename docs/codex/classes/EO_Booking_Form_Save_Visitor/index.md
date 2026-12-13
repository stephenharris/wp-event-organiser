# EO_Booking_Form_Save_Visitor <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 2.0.0</div>
- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-save-visitor.php - line 12

Saves the data in the booking form to the database

```
$visitor = new EO_Booking_Form_Save_Visitor();
$form->accept( $visitor );
```

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $booking_id )` |
| `public` | [#](./) `visit( $element )` |
| `public` | [#](./) `visit_enter( $element )` |
| `public` | [#](./) `visit_leave( $element )` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `protected` | $ignore | Element types that will be 'saved'. |
| `protected` | $booking\_id |  |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 2.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
