# EO_Booking_Form_Factory <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-factory.php - line 24

Handles creation of new and 'existing' (in database) forms.

Ensures the create/retrieved form has the required fields.
Performs backwards-compatability routines for old data sets.

//Existing booking form
$form = EO\_Booking\_Form\_Factory::get\_form( $form\_id );

//New booking form
$form = EO\_Booking\_Form\_Factory::get\_form( array(
'id' => 'my-form-id',
'title' => 'Bookings',
'elements' => array(
'my-element-id' => array(
'type' => 'input',
'label' => 'Foobar'
),
...
)
) );

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `create( $attributes )` Create a new form from the given attributes  $attributes['elements'] is extracted for creating elements in the form. Remaining $attributes are passed to EO\_Booking\_Form::\_\_construct() |
| `public` | [#](./) `get_form( $form_id )` Retrieve an existing form by ID from the database  Booking forms are stored as eo\_booking\_form post types. The data relating to the form is stored as post meta. Direct access is strongly discouraged.  This method retrieves that data and generates the booking form. |
| `public` | [#](./) `get_event_form( $form_id, $event_id )` Retrieves a booking form for a specific event.  This gives the booking form context. It adds hidden fields for event ID & occurrence ID and populate data from $\_POST |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `public` | $forms |  |
| `public` | $event\_forms |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
