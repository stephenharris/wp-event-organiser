# eo_delete_venue

<div class="eo-api-since">Since 1.4.0</div>
```
eo_delete_venue( $venue_id )
```

- **Located:** event-organiser/includes/event-organiser-venue-functions.php - line 676
- **Package:** venue-functions

Deletes a venue in the database.

Calls wp\_delete\_term() to delete the taxonomy term
Deletes all the venue's meta

## Parameters

| Type | Parameter | Description |
| --- | --- | --- |
| `int` | $venue\_id | the Term ID of the venue to update |

## Return value

| Type | Description |
| --- | --- |
| `bool|\WP_Error` | false or error on failure. True after sucessfully deleting the venue and its meta data. |

## Hooks

|  |  |  |
| --- | --- | --- |
| `action` | `eventorganiser_venue_deleted` |  |

## Changelog

| Version | Description |
| --- | --- |
| 1.4.0 |  |

© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
