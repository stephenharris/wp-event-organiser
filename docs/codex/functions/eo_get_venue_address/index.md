# eo_get_venue_address

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venue_address( $venue_slug_or_id = '' )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 421
- **Package:** venue-functions

Returns an array with address details of the event's venue.

The keys consist of

- 'address'
- 'city'
- 'state' - the state/province/county of the venue
- 'postcode'
- 'country'

If used without any arguments uses the venue of the current event.

### Examples

Return the details of venue 16. **(Please note when using the ID it must be an integer - that is 16 not '16').**

```
$address_details = eo_get_venue_address(16);
    //$address_details = eo_get_venue_address('16'); This method is incorrect.
```

Print the post-code of venue 'my-venue-slug'

```
$address_details = eo_get_venue_address('my-venue-slug');
    echo "The post code of 'my-venue-slug' is: ".$address_details['postcode'];
```

Return the details of the venue of event 23 we can use `eo_get_venue()` to obtain the venue ID.

```
$venue_id = eo_get_venue(23);
   $address_details = eo_get_venue_address($venue_id);
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int|string` | $venue\_slug\_or\_id = '' | The venue ID (as an integer) or slug (as a string). Uses venue of current event if empty. |

## Return value

| Type | Description |
| --- | --- |
| `array` | Array of venue address details |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
