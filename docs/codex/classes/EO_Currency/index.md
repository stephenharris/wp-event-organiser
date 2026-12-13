# EO_Currency <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/class-currency.php - line 3

## Methods

| Visibility | Signature |
| --- | --- |
| `private` | [#](./) `__construct( $iso_code, $name, $symbol )` |
| `public` | [#](./) `get_from_iso_code( $iso_code )` |
| `private` | [#](./) `create_currency_instance( $iso_code )` |
| `public` | [#](./) `get_iso_code(  )` |
| `public` | [#](./) `get_name(  )` |
| `public` | [#](./) `get_symbol(  )` |
| `public` | [#](./) `equals( $other )` |
| `public` | [#](./) `get_currencies(  )` Returns an array of available currencies.  By default only currencies supported by PayPal are included/   ```   currency identifier => array(      'name'        => currency name,      'symbol'      => currency symbol,      'symbol_html' => symbol in html   ) ``` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `private` | $name |  |
| `private` | $symbol |  |
| `private` | $currencies\_cache |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
