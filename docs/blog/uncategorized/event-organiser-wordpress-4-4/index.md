# Event Organiser & WordPress 4.4

# Event Organiser & WordPress 4.4

By
[Stephen Harris](https://wp-event-organiser.com/blog/author/stephenharris/ "Stephen Harris") 
on
December 9, 2015

---

**Update (9th December):**

- 2.13.7 has been released to address the bug with the event list widget and WordPress 4.4
- A [bug in WordPress 4.4](https://core.trac.wordpress.org/ticket/34723) has been reported (and a patch submitted) which may cause a warning on the single event page. A workaround is enable Tags in *Settings > Event Organiser > General*
- No conflict with JetPack was found

---

Event Organiser had been tested prior to WordPress’ 4.4 release yesterday. Unfortunately that testing did not uncover a defect with **event widgets with titles** when running on WordPress 4.4.

This defect was [identified earlier today](https://wordpress.org/support/topic/wp-44-event-widget-shows-no-events?replies=4) and a [patch has been created](https://github.com/stephenharris/Event-Organiser/commit/918e33842a0d35731d428890dc4b6cc102450b80), with the intention of releasing an update later today (subject to tests & review).

You can fix the bug yourself if you feel comfortable doing so by applying the [patch](https://github.com/stephenharris/Event-Organiser/commit/918e33842a0d35731d428890dc4b6cc102450b80) (it is a one-line addition) or you can resolve the issue by removing the widget title.

Lastly, there is a potential issue with Event Organiser & JetPack on WordPress 4.4 – this report is as of yet unverified, but if you have encountered any issues with Event Organiser & JetPack, I’d encourage you to [get in touch](https://wp-event-organiser.com/contact).

Apologies for any inconvenience caused.




---

Date posted: December 9, 2015 | Author: [Stephen Harris](https://wp-event-organiser.com/blog/author/stephenharris/ "Posts by Stephen Harris")

Categories: [Uncategorized](https://wp-event-organiser.com/blog/category/uncategorized/)
