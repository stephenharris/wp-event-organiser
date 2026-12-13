# EO_AbstractCSV <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/class-abstract-csv.php - line 3

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $items, $headers, $delimiter, $quote_character )` Constructor |
| `public` | [#](./) `set_headers( $headers )` |
| `public` | [#](./) `set_items( $items )` |
| `public` | [#](./) `get_headers(  )` |
| `public` | [#](./) `get_items(  )` |
| `public` | [#](./) `set_delimiter( $delimiter )` Set the delimiter for the CSV generation |
| `public` | [#](./) `set_quotation_character( $quotation_character )` Set the text delimiter for the CSV generation |
| `public` | [#](./) `render_with_headers(  )` |
| `public` | [#](./) `render_without_headers(  )` |
| `protected` | [#](./) `get_cell( $header, $item )` Return the contents of an individual cell |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `protected` | $allowed\_delimiters |  |
| `protected` | $allowed\_quotation\_chars |  |
| `protected` | $delimiter | Delimiter used. |
| `protected` | $set\_quotation\_character | Text delimiter |
| `protected` | $headers |  |
| `protected` | $items |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
