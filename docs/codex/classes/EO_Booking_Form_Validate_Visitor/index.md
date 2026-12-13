# EO_Booking_Form_Validate_Visitor <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 2.0.0</div>
- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-validate-visitor.php - line 15

Validates each element of the booking form

The visitor class visits each element in the booking form, and checks
it for any errors, and adds the appropriate error to the element and form.

```
$visitor = new EO_Booking_Form_Validate_Visitor();
$form->accept( $visitor );
```

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $deprecated )` |
| `public` | [#](./) `visit( $element )` |
| `public` | [#](./) `visit_enter( $element )` |
| `public` | [#](./) `visit_leave( $element )` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `protected` | $ignore |  |

## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 2.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
