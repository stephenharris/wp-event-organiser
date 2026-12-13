# eo_get_currency_symbol <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.0</div>
```
eo_get_currency_symbol( $iso_code )
```

**Deprecated:** 2.0.0 Use EO\_Currency::get\_from\_iso\_code

- **Located:** event-organiser-pro/includes/utility-functions.php - line 78
- **Package:** utility-functions

Returns the symbol for a given currency (identified by its currency code).

The currency code is as given by eventorganiser\_get\_currencies().

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $iso\_code | The currency code |

## Return value

| Type | Description |
| --- | --- |
| `string` | The currency symbol. False if currency is not recognised. |

## Changelog

| Version | Description |
| --- | --- |
| 1.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
