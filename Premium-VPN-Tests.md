# Premium VPN Tests

## Android (purchase) -> desktop (link)

### Android -> iOS
### desktop -> Android

#### VPN - sign up
<details>

1. New profile, launch Brave.
1. Load `account.bravesoftware.com`
1. Enter a new test/throwaway email address, e.g. [brave@mailinator.com](https://github.com/brave/qa-resources/wiki/%60brave@mailinator.com%60)
1. Click on the Get login link button.
1. Check for a confirmation email (for e.g. but use your own: brave@mailinator.com, can be used with https://www.mailinator.com/v4/public/inboxes.jsp?to=brave) and click either the embedded Confirm your access button or the link.
1. Confirm the tab opens on https://account.brave.com/account.
1. Confirm Account heading.
1. Confirm Email address subheading.
1. Confirm your email address is listed, in a read-only textfield.
1. Confirm Your plan subscriptions heading.
1. Confirm Brave Talk Premium plan for current $/month price.
1. Confirm Edit payment link.
1. Confirm Cancel link.
1. Click the Complete payment button.
1. Confirm you are taken to a Stripe checkout page, similar to https://checkout.stripe.com/pay/cs_test_b....
1. Confirm there is a <- Brave Software nav link which returns you to https://account.brave.software/plans/?intent=checkout&order_id=8....
1. Fill out valid test data for all fields, using https://stripe.com/docs/testing#cards.
1. Ensure the email address used here matches the one on the account page.
1. Click Subscribe.
1. Confirm, after some processing time, it automatically redirects and loads https://talk.brave.com

</details>

### desktop -> iOS
### iOS -> Android
### iOS -> desktop