# eo_array_combine_assoc

```
eo_array_combine_assoc( $key_array, $value_array )
```

- **Located:** event-organiser/includes/event-organiser-utility-functions.php - line 1752
- **Package:** utility-functions

Combines two arrays by joining them by their key.

This is similar to array\_combine, but rather than combining
by index, the array is combined by key. Any keys not found
in both are ignored.

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `array` | $key\_array | Array whose values form the keys of the returned array |
| `array` | $value\_array | Array whose values form the values of the returned array |

## Return value

| Type | Description |
| --- | --- |
| `array` | The combined array |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
