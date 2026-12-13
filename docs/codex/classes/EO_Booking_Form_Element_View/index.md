# EO_Booking_Form_Element_View <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-element-view.php - line 12

Abstract class for booking form element (front-end) view.

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $element )` Sets up the view instance and attaches the mode. |
| `public` | [#](./) `get_class(  )` Returns the CSS class of this element  Gets admin-set classes and adds the appropriate core class. |
| `public` | [#](./) `get_name( $component )` Returns the field name for use with the `name=""` attribute Please note that `$this->element->get_field_name()` is where an element looks for its data in `$_POST`. As such, barring some exceptional circumstances, (EO\_Booking\_Form\_Element\_Antispam\_View) this method should not be over-riddden. |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `public` | $element | The EO\_Booking\_Form\_Element instance attached to this model. |
| `public` | $prefix | Prefix used by the view. |
| `public` | $wrap | How the field should be wrapped %1$s - Classes for the form field (e.g. classes to indicate an error for this field) %2$s - The actual content of the element view %3$s - The element ID %4$s - Element style - internal use only (i.e. conditional logic visibility). |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
