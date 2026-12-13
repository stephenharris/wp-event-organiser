# eo_remote_geocode <span class="eo-chip eo-chip-pro">Pro</span>

<div class="eo-api-since">Since 1.2</div>
```
eo_remote_geocode( $address )
```

- **Located:** event-organiser-pro/includes/functions.php - line 597
- **Package:** general-functions

Given an address, returns the latitude-longtitude co-ordinates of that address.

By default uses *[Nominatim Search Service](http://open.mapquestapi.com/nominatim/)* to geocode an address. The result is cached for 1 week.
Returns the an array of latitude-longtitude co-ordinates, indexed by 'lat', and 'lng'.

Applies the filter `eventorganiser_remote_geocode` to allow plug-ins to change the service provider or append an API key
if this becomes necessary

Please note that this function is offered without any gurantee of accurracy. *Please note that
the default service provider may in the future require an API key - this canbe added usign the
above filter*

### Example

The following retreives all events within 10 miles of Windsor Castle

```
$venue_query = array(
        'proximity' => array(
                'center' => eo_remote_geocode( "Windsor [castle]" ),
                'distance' => 10,
                'unit' => 'miles',
                'compare' => '<='
        ),
     );

     $events = eo_get_events( array(
                 'event_start_after' => 'now',
                 'venue_query' => $venue_query,
               ));
```

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string` | $address |  |

## Return value

| Type | Description |
| --- | --- |
| `array` | Indexed by 'lat' and 'lng' |

## Hooks

|  |  |  |
| --- | --- | --- |
| `filter` | `eventorganiser_remote_geocode` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.2 |  |

## Resources

- [Nominatim Search Service](http://open.mapquestapi.com/nominatim/)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
