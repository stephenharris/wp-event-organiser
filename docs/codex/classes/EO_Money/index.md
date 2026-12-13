# EO_Money <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/class-money.php - line 3

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `__construct( $amount, $currency )` |
| `public` | [#](./) `get_amount(  )` |
| `public` | [#](./) `get_currency(  )` |
| `public` | [#](./) `add( $money )` |
| `public` | [#](./) `subtract( $money )` |
| `public` | [#](./) `convert( $new_currency, $conversion_ratio )` Convert to a new currency.  The ratio expresses the amount of the new currency equal to one unit of the existing currency. For example to convert GBP to USD (assuming 1 GBP = 1.33 USD), pass 1.33 |
| `public` | [#](./) `equals( $money )` |
| `public` | [#](./) `compare( $money )` |
| `private` | [#](./) `assert_same_currency( $money )` |
| `public` | [#](./) `is_in_currency( $currency )` |
| `private` | [#](./) `is_same_currency( $money )` |
| `public` | [#](./) `minimum(  )` |
| `public` | [#](./) `maximum(  )` |
| `private` | [#](./) `is_integer( $val )` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `private` | $amount\_in\_base\_unit | Amount, expressed in the smallest units of $currency (eg cents) |
| `private` | $currency |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
