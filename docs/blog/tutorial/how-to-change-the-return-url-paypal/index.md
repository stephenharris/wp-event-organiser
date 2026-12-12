# How To Change The Return Url (PayPal)

# How To Change The Return Url (PayPal)

By
[Stephen Harris](https://wp-event-organiser.com/blog/author/stephenharris/ "Stephen Harris") 
on
June 3, 2013

As mentioned in [this article on enabling auto-redirect](../automatically-redirecting-users-back-to-your-site-paypal/index.md), setting the return url [in PayPal accounts] will not affect the url they are redirected too as the plug-in specifies the return url when it sends the user to the gateway.

By default users are returned to the booking page with a thank you noticed displayed at the top. To change the page to which they’re returned you can use the `eventorganiser_pre_gateway_checkout_paypal` hook. This filter, filters the cart array, before it is used to generate the url to which the bookee is sent to complete payment.

More generally, to filter a gateway’s cart:

```
 eventorganiser_pre_gateway_checkout_{$gateway}
```

(with the exception of the ‘offline’ gateway).

Since carts differ from gateway to gateway, the following is only intended for the **PayPal gateway**.

```
add_filter( 'eventorganiser_pre_gateway_checkout_paypal', 'set_my_custom_return_url', 10, 2 );
function set_my_custom_return_url( $cart, $booking ){

     //In case redirect depends on booking or event information:
     $booking_id = $booking['booking_id'];
     $event_id = $booking['event_id'];
     $occurrence_id = $booking['occurrence_id'];

     $cart['return'] = 'http://mysite.com/thankyou/';

     //Don't forget to return the $cart;
     return $cart;
}
```




---

Date posted: June 3, 2013 | Author: [Stephen Harris](https://wp-event-organiser.com/blog/author/stephenharris/ "Posts by Stephen Harris")

Categories: [Tutorial](https://wp-event-organiser.com/blog/category/tutorial/)

Categories: Tags: [gateway](https://wp-event-organiser.com/blog/tag/gateway/) [PayPal](https://wp-event-organiser.com/blog/tag/paypal/) [redirect](https://wp-event-organiser.com/blog/tag/redirect/)
