# EO_Booking_Form <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form.php - line 9
- **Package:** booking-form

The Booking Form class

This should be instaniated via [EO\_Booking\_Form\_Factory](../EO_Booking_Form_Factory/)

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $parameters )` Forms should be instantiated via [EO\_Booking\_Form\_Factory](../EO_Booking_Form_Factory/)  $parameters is an array which must have an 'id' index (form ID), other keys that can be used:   - 'title', - 'notice\_classes' //this maybe deprecated, it pertains to the form view - 'error\_classes' //this maybe deprecated, it pertains to the form view - 'button\_text' //deprecated. Change property of button element instead - 'button\_classes' //deprecated. Change property of button element instead |
| `public` | [#](./) `get_type_name(  )` |
| `public` | [#](./) `add_element( $element, $settings )` Add an element to the form.  `$element` may be an instance of @see{iEO\_Booking\_Form\_Element} or JSON array specifying an element type (`input`, `select`, `radio` etc) |
| `public` | [#](./) `remove_element( $element_id )` Remove an element from the form. |
| `public` | [#](./) `get_element( $element_id )` Get the specified form element.  This method looks in nested elements too. |
| `public` | [#](./) `get_elements(  )` Returns an array of form elements |
| `public` | [#](./) `flatten_elements(  )` Returns all elements in the form in a flattened array |
| `public` | [#](./) `save( $booking_id )` Method for saving received data to the database.  Loops through each of the form's elements calling their save method, passing the booking ID associated with the form submission. |
| `public` | [#](./) `get_form_notice_classes(  )` Returns the classes added to the form notices |
| `public` | [#](./) `get_form_error_classes(  )` Returns the classes added to the error messages Will be deprecated. Pertains to form view |
| `public` | [#](./) `get_form_title(  )` Get the user-specified option for the booking section title. |
| `public` | [#](./) `is_simple_booking_mode(  )` Is the form option set to 'simple booking mode' |
| `public` | [#](./) `form_hidden_fields(  )` Deprecated. Kept for backwards compatability. Do not use. |
| `public` | [#](./) `get_view(  )` Deprecated. Kept for backwards compatability. Do not use. |
| `public` | [#](./) `get_form_button_text(  )` Returns the booking submit button text |
| `public` | [#](./) `get_form_button_classes(  )` Returns the classes added to the booking submit button |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `public` | $id | The form's ID (post ID) |
| `public` | $elements | Array of EO\_Booking\_Form\_Element |
| `public` | $errors | WP\_Error object containing errors from the user submission. |
| `protected` | $parameters | Array of parameters. Currently used for |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
