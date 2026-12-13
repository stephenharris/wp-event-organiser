# eo_get_venues

<div class="eo-api-since">Since 1.0.0</div>
```
eo_get_venues( $args = array() )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 492
- **Package:** venue-functions

Retrieve array of venues. Acts as a wrapper for [get\_terms()](https://codex.wordpress.org/Function_Reference/get_terms), except hide\_empty defaults to false.

The list of arguments that `$args` can contain, which will overwrite the defaults:

- **orderby** - Default is 'name'. Can be name, count, slug, city, state, country, postcode, address
  or distance (when used with a [proximity-query](http://wp-event-organiser.com/pro-features/event-venue-queries/))
- **order** - ASC|DESC Default is ASC.
- **hide\_empty** - Default is 0 (false)
- **exclude** - Default is an empty array. An array, comma- or space-delimited string
  of term ids to exclude from the return array. If 'include' is non-empty,
  'exclude' is ignored.
- **include** - Default is an empty array. An array, comma- or space-delimited string
  of term ids to include in the return array.
- **number** - The maximum number of terms to return. Default is to return them all.
- **offset** - The number by which to offset the terms query.
- **fields** - Default is 'all', which returns an array of term objects.
  If 'fields' is 'ids' or 'names', returns an array of integers or strings, respectively.
- **slug** - Returns terms whose "slug" matches this value. Default is empty string.
- **search** - Returned terms' names will contain the value of 'search',
- **case-insensitive**. Default is an empty string.

### Example

```
$venues = eo_get_venues();

    if( $venues ){
         echo '<ul>';
         foreach($venues as $venue):
      $venue_id = (int) $venue->term_id;
              printf('<li> <a href="%s">%s</a>', eo_get_venue_link($venue_id), esc_html($venue->name));
         endforeach;
         echo '</ul>';
    }
```

The retreive all venues within 10 miles of Windsor Castle

```
$meta_query = array(
        'proximity' => array(
                'center' => eo_remote_geocode( "Windsor [castle]" ),
                'distance' => 10,
                'unit' => 'miles',
                'compare' => '<='
        ),
     );

     $venues = eo_get_venues( array( 'meta_query' => $meta_query ) );
```

See [documentation on venue meta queries](http://wp-event-organiser.com/pro-features/event-venue-queries/).

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `string|array` | $args = array() | The values of what to search for when returning venues |

## Return value

| Type | Description |
| --- | --- |
| `array` | List of Term (venue) Objects |

## Changelog

| Version | Description |
| --- | --- |
| 1.0.0 |  |

## Related

- [eo\_remote\_geocode()](../eo_remote_geocode/)

## Resources

- [Documentation on event-venue meta queries](http://wp-event-organiser.com/pro-features/event-venue-queries/)
- [Gist for creating an archive page of all the venues](https://gist.github.com/3902494)
- [get\_terms()](https://codex.wordpress.org/Function_Reference/get_terms)

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
