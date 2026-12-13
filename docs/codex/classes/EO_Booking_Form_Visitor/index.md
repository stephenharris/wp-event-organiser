# EO_Booking_Form_Visitor <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 2.0.0</div>
- **Located:** event-organiser-pro/includes/form-customiser/class-eo-booking-form-visitor.php - line 16

Hierarchical Visitor

The (hierarchical) visitor allows us to visit each element in a booking form.
Elements with children (EO\_Booking\_Form\_Element\_Parent) are passed to visit\_enter(), to
process that element. Returning true in that method will continue the iteration to its child
elements. Other elements are passed to visit() for processing. An EO\_Booking\_Form\_Element\_Parent
is passed to visit\_leave() when its children have been processed (or skipped).

A 'process' here is very generic and is defined by the concrete child classes.

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `visit_enter( $element )` Called when processing an element with children |
| `public` | [#](./) `visit( $element )` Called when processing a standard element (without children) |
| `public` | [#](./) `visit_leave( $element )` Called when having completed an element with children.  This will be called even if we |

## Properties



## Hooks



## Changelog

| Version | Description |
| --- | --- |
| 2.0.0 |  |

## Resources

- [Hierarchical Visitor Pattern](http://c2.com/cgi/wiki?HierarchicalVisitorPattern)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
