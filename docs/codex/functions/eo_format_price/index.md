# eo_format_price <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_format_price( $price, $show_currency_symbol = true )
```

- **Located:** event-organiser-pro/includes/utility-functions.php - line 23
- **Package:** utility-functions

Format a price (float). Optionally appends/prepends currency symbol.

Formats a float value to two decimal places. If $currency is true it then appends
(or prepends depending on currency\_position option) the currency symbol as
selected by currency.

Applies filter `eventorganiser_format_price`.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `float|\EO_Money` | $price | The amount to be formatted |
| `bool` | $show\_currency\_symbol = true | True to add currency symbol. False otherwise. |

## Return value

| Type | Description |
| --- | --- |
| `string` | The formatted price |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_format_price` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
