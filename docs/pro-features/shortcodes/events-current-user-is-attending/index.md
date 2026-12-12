# Events current user is attending

# Events current user is attending

This shortcode displays the events that the logged-in user is attending. By default it displays only **future** events.

Although the template can be edited to display the events in any format, it is intended to display events in a similar format to the archive/category/venue pages. If you wish to display just a simple ‘list’, an alternative method of displaying events a user is attending is

```
 [[eo_events users_events=true]]
```

However, this too can be edited to display events in any format (see [documentation on event list shortcode](https://wp-event-organiser.com/documentation/shortcodes/event-list-shortcode/))

## Usage

```
 [events_attending att1="val1" att2="val2"]
```

## Attributes

All the shortcode attributes supported by `[[eo_events]]` (see [documentation](https://wp-event-organiser.com/documentation/shortcodes/event-list-shortcode/)) are supported here.

**posts\_per\_page**
:   The number of booking to display on each page. Use ‘-1’ to display all. Defaults 20

**orderby**
:   Defaults to “eventstart”

**order**
:   “ASC” or “DESC”. Defaults DESC.

**event\_start\_after**
:   Date in Y-m-d format or relative date. Defaults to “now”

## Template

By default the shortcode displays events in similar format to the archive/category/venue pages, you can edit this by moving the template `events-user-attending.php` to your theme and editing it there. See [editing the templates](https://wp-event-organiser.com/documentation/editing-the-templates/).
