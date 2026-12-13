# EO_Booking_Form_Elements_View <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-elements-view.php - line 11
- **Package:** booking-form

Class for displaying a collection of field elements

The class doesn't use any templates: it iterates over the elements and creates views
for each ([EO\_Booking\_Form\_Element\_View](../EO_Booking_Form_Element_View/)), and renders method itside the views 'wrapper'
with appropriate error classes (where appropriate) applied.

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $elements )` Constructs and initialises the form |
| `public` | [#](./) `render(  )` Loops over the forms elements and renders the element's view |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `protected` | $\_elements |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
