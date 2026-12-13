# EO_Email_Template_Tag_Registry <span class="eo-chip eo-chip-pro">Pro</span>

- **Located:** event-organiser-pro/includes/class-eo-email-template-tag-registry.php - line 24

Class used to registeer and store e-mail tags.

To register an e-mail tag:

```
EO_Email_Template_Tag_Registry::register( 'mytag', 'mytag_callack' );
function mytag_callack( $tag, $atts, $context ){
    //$tag is 'mytag'
    //$atts is an array of attributes used with the tag, e.g. %mytag foo=bar hello=world%
    //will given an attrbutes array: array( 'foo' =&gt; 'bar', 'hello' =&gt; 'world' );
    //$context is an array indexed by 'booking_id', 'event_id', 'occurrence_id' etc. with
    //appropriate values for the context of the e-mail.

}
```

**Your callbacks must return a value, not print it**

To de-register an existing tag you can either register an alternative callback or

```
EO_Email_Template_Tag_Registry::deregister( 'mytag' );
```

## Methods

| Visibility | Signature |
| --- | --- |
| `public` | [#](./) `register( $tag, $callback )` Register a callback for a tag.  Your callback is responsible for replacing the tag with an appropriate value. The callback **must not** print, but return a value. |
| `public` | [#](./) `get_tags(  )` |
| `public` | [#](./) `deregister( $tag )` |

## Properties

| Visibility | Property / Description |
| --- | --- |
| `public` | $tags |  |

## Hooks



© Copyright 2019 by [Canalside Digital](http://wp-event-organiser.com). Documentation last updated 6th June 2019, 9:44pm.
