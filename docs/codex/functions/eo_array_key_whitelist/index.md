# eo_array_key_whitelist

```
eo_array_key_whitelist( $array, $whitelist = array() )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 1709
- **Package:** utility-functions

Given an array, it returns only the values whose key exists in a given key whitelist.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $array | The array for which we wish to weed out non whitelisted values. |
| `array` | $whitelist = array() | An array of permissable keys. |

## Return value

| Type | Description |
| --- | --- |
| `array` | The original array with non-permissable keys removed |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
