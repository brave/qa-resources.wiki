# Brave Talk Test Plan, MVP

## [MVP launch tracker](https://github.com/brave/brave-together/issues/112) (GitHub)

Development | Staging | Beta | Production
------------|------------|------|-----------
`talk.bravesoftware.com` | `talk.brave.software` | `talk-beta.brave.com` | `talk.brave.com`
`account.bravesoftware.com` | `account.brave.software`| `N/A` | `account.brave.com` | `N/A` |
`TBD` | `TBD` | `N/A` | `subscriptions.bsg.brave.com`
`TBD` | `meet.jit.si` | `beta.meet.jit.si` | `8x8.vc`

### Non Brave-Browser Roadblocks
- [ ] Verify loading `talk.brave.com` with each of the below browsers shows the orange `Download Brave` button; clicking on it loads `https://brave.com/download/bravetalk`, finally redirecting to `https://brave.com/?ref=LVT920`:
 - [ ] Chrome [desktop, mobile]
 - [ ] Safari [desktop, mobile]
 - [ ] Firefox [desktop]

### Minimum iOS-Version `(12.5+`) Roadblocks
- [ ] Verify using unsupported iOS versions (< = `ios 12.4`) gives the `Brave Talk requires that your device is running the latest version of iOS.  Please upgrade.  Yes, this is an inconvenience and we do apologize!` message.
- [ ] Verify the `Download Brave` button on `https://brave.com/?ref=LVT920` (from above) links to `https://laptop-updates.brave.com/download/LVT920`.

### New Brave user (no account), Ads _disabled_ - `start call`
- [ ] New profile, launch Brave.
- [ ] Load `talk.brave.com`.
- [ ] Click `Start call`.
- [ ] Confirm you see a `To start a free call, turn on Brave Rewards` roadblock dialog.
- [ ] Click on the `x` and confirm the dialog dismisses.  Clicking again on the `Start call` button invokes it again.
- [ ] Enable Rewards via any of these methods/locations:
  - [ ] via the BAT-logo icon in the URL bar
  - [ ] via the final onboarding slide on `brave://welcome`
  - [ ] via the `Start using Rewards` button on `brave://rewards`
  - [ ] via the new-tab page's `Brave Rewards` widget
  - [ ] via an inline tip button on `https://twitter.com/bravelaurenwags` or `https://reddit.com/u/alex_the_brave`
- [ ] Confirm the page automatically refreshes and gives you the `Creating the meeting room...` interstitial.
- [ ] Confirm you are now on a talk URL such as `talk.brave.com/osq24izezq1m0pvXg6K60-mJ7j22S3siQHXtgN-2oU8`, and are prompted for microphone/video-camera permissions.

### New Brave user (no account), Ads _enabled_ - `start call`
- [ ] New profile, launch Brave.
- [ ] Open a new-tab page and click on `Start using Rewards` using any of the following:
  - [ ] via the BAT-logo icon in the URL bar
  - [ ] via the `Start using Rewards` button on `brave://rewards`
  - [ ] via the new-tab page's `Brave Rewards` widget
  - [ ] via an inline tip button on `https://twitter.com/bravelaurenwags` or `https://reddit.com/u/alex_the_brave`
- [ ] Load `talk.brave.com`.
- [ ] Click `Start call`.
- [ ] Confirm the page automatically refreshes and gives you the `Creating the meeting room...` interstitial.
- [ ] Confirm you are now on a talk URL such as `talk.brave.com/osq24izezq1m0pvXg6K60-mJ7j22S3siQHXtgN-2oU8`, and are prompted for microphone/video-camera permissions.

### Premium user - `sign up`
- [ ] New profile, launch Brave.
- [ ] Open a new-tab page and click on `Start using Rewards`.
- [ ] Load `talk.brave.com`.
- [ ] Click on the `Get Premium for ${price}/mo` button.
- [ ] Enter a new test/throwaway email address, e.g. [`brave@mailinator.com`](`brave@mailinator.com`)
- [ ] Click on the `Get login link` button.
- [ ] Check for a confirmation email (for e.g. but use your own: `brave@mailinator.com`, can be used with `https://www.mailinator.com/v4/public/inboxes.jsp?to=brave`) and click either the embedded `Confirm your access` button or the link.
- [ ] Confirm the tab opens on `https://account.brave.com/account`.
- [ ] Confirm `Account` heading.
- [ ] Confirm `Email address` subheading.
- [ ] Confirm your email address is listed, in a read-only textfield.
- [ ] Confirm `Your plan subscriptions` heading.
- [ ] Confirm `Brave Talk Premium` plan for current $/month price.
- [ ] Confirm `Edit payment` link.
- [ ] Confirm `Cancel` link.
- [ ] Click the `Complete payment` button.
- [ ] Confirm you are taken to a Stripe checkout page, similar to `https://checkout.stripe.com/pay/cs_test_b....`
- [ ] Confirm there is a `<- Brave Software` nav link which returns you to `https://account.brave.software/plans/?intent=checkout&order_id=8....`
- [ ] Fill out valid test data for all fields, using `https://stripe.com/docs/testing#cards`.
- [ ] Ensure the email address used here matches the one on the account page.
- [ ] Click `Subscribe`.
- [ ] Confirm, after some processing time, it automatically redirects and loads `https://talk.brave.com`.

### Premium user - `promo code`
#### PREREQUISITE: run `Premium user - sign up`, but don't click `Subscribe`
- [ ] With a Brave Talk Premium plan added, with valid payment details:
 - [ ] Under `Subtotal`, click on `Add promotion code`.
 - [ ] Add in a valid promo code.
 - [ ] Click on `Apply`.
 - [ ] Confirm `Total due today` drops to `$0.00`.
 - [ ] Click `Subscribe`.
 - [ ] Confirm, after some processing time, it automatically redirects and loads `https://talk.brave.com`.

### Premium user - `log in`
#### PREREQUISITE: run `Premium user - sign up`
- [ ] Load `https://talk.brave.com`
- [ ] Click on the `Log in` link beneath the `Get Premium...` button.
- [ ] Enter your Brave Premium-enabled email address and click the `Get Login link`.
- [ ] Confirm you see `A login email is on the way` page, which has a `try again` link.
- [ ] Click on either the `Log in to Brave` button or link in the email.
- [ ] Confirm you are redirected and logged in to a page like `https://account.brave.com/account/?intent=recover&product_id=8297c863-bdd8-4ef4-b988-d9e461982c5a`, and then to `https://account.brave.com`.

### Premium user - `logged-in state`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Load `talk.brave.com`.
- [ ] Confirm that after logging in with a Premium-enabled account, you are not shown the `Get Premium for ${price}/mo` button nor the `Already have Premium?  Log in.` link beneath.

### Premium user - `Go to Brave Talk`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Click on the blurple-colored `Go to Brave Talk` button, available on the `Plans` screen, under `Your plan subscriptions`.
- [ ] Confirm you get redirected to `talk.brave.com`, and are *NOT* shown the `Get Premium for ${price}/mo` button and the `Already have Premium?  Log in.` link beneath.
- [ ] Click `Start call`.
- [ ] Confirm the page automatically refreshes and gives you the `Creating the meeting room...` interstitial.
- [ ] Confirm you are now on a talk URL such as `talk.brave.com/osq24izezq1m0pvXg6K60-mJ7j22S3siQHXtgN-2oU8`, and are prompted for microphone/video-camera permissions.

### Premium user - `edit payment - failed`
#### PREREQUISITE: run `Premium user - log in`
- [ ] On the `Account` pane, click on the `Edit payment` link under `Your plan subscriptions`.
- [ ] Confirm you are taken to a Stripe page.
- [ ] Enter invalid [expired, random, etc.] pieces of the credentials.
- [ ] Confirm Stripe catches errors and only proceeds when all pertinent information is correct.

### Premium user - `edit payment - success`
#### PREREQUISITE: run `Premium user - log in`
- [ ] On the `Account` pane, click on the `Edit payment` link under `Your plan subscriptions`.
- [ ] Confirm you are taken to a Stripe page.
- [ ] Confirm you can add a new card
- [ ] Confirm once your new card is added, you can delete the old card.
- [ ] Click on `Return to Brave Software`
- [ ] Confirm you are taken to `account.brave.com/account` where your plan subscription is valid.

### Premium user - `cancel subscription - success`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Load `account.brave.com/account`.
- [ ] Click the `Cancel` button.
- [ ] Click on the white `Cancel subscription` button.
- [ ] Confirm you get a confirmation `Your plan has been cancelled.` message.
- [ ] Click on `Return to account`.
- [ ] Confirm the cancellation notice disappears, and you are on `account.brave.com/account`.
- [ ] Confirm under `Your plan subscriptions` you see a notice `Your subscription has been canceled.  Access until [date].`

### Premium user - `Renew` - same card info
### PREREQUISITE: run `Premium user - cancel subscription - success`
- [ ] Click on the `Renew` button.
- [ ] Confirm you are taken to the Stripe checkout page.
- [ ] Confirm current credit card details are prefilled accurately.
- [ ] Click `Subscribe`.
- [ ] Confirm `talk.brave.com` loads and you see only a `Start call` button (later, My Account at top right header)
- [ ] Click `Start call` and load the URL in 2 or more _other_ browsers (**not** windows or tabs of same browser)
- [ ] Confirm the 3rd participant's attempt to join loads a page which says `Sorry, this room is full.`

### Premium user - `Renew` - new card info
### PREREQUISITE: run `Premium user - cancel subscription - success`
- [ ] Click on the `Renew` button.
- [ ] Confirm you are taken to the Stripe checkout page.
- [ ] Add new card details.
- [ ] Click `Subscribe`.
- [ ] Confirm `talk.brave.com` loads and you see only a `Start call` button (later, My Account at top right header)
- [ ] Click `Start call` and load the URL in 2 or more _other_ browsers (**not** windows or tabs of same browser)
- [ ] Confirm the 3rd participant's attempt to join loads a page which says `Sorry, this room is full.`

### Premium user - `log out`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Confirm the tab opens on `https://account.brave.com/account`.
- [ ] Click on the `Log out` button at the top-right corner.
- [ ] Confirm you are logged out and taken back to `https://account.brave.com`, with the `Log in, or create an account` flow presented.

### Premium user - `delete my account`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Click on the `Delete my account` button.
- [ ] Confirm `https://support.brave.com/hc/en-us/requests/new?ticket_form_id=360003078831` loads.

### Premium user - `recording`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Click on `Start call`.
- [ ] Verify a call is started, and the `Participants` button is enabled in the bottom toolbar.
- [ ] Confirm you can invite > 1 additional participants, and all are able to join the call (up to 100).
- [ ] Confirm clicking `...` shows a `Start recording` menu item.
- [ ] Click on the `Start recording` menu item.
- [ ] Click on the `Start recording` button in the popup.
- [ ] Confirm you hear `Recording is on`.
- [ ] Confirm you see `Recording started` popup with a `Copy Link` link and an `(x)`.
- [ ] Click on `Copy Link`.
- [ ] Confirm a link like `https://api-vo.jitsi.net/jaas-recordings/us-east-1/vpaas-magic-cookie-a4818bd762a044998d717b70ac734cfe/ijafesvjdyutsgnt` gets copied to your system clipboard.
- [ ] Click on `...` and choose `Stop recording`.
- [ ] In the resulting `Are you sure you would like to stop the recording popup?` click on `Cancel`.
- [ ] Click on `...` and now choose `Stop recording`, followed by `Confirm`.
- [ ] Verify you hear `Recording has stopped`.
- [ ] Paste your copied link and confirm you can download and play the recorded conference call.

## New Brave user - `private window`
- [ ] New profile.
- [ ] Launch Brave.
- [ ] Choose `File` -> `New private window`.
- [ ] Confirm you are able to join a 1:1 call with another participant (must use another browser, not just tab/window); copy the URL.
- [ ] Confirm you get `Sorry, this room is full.` error message when joining with another browser from shared call URL.

## New Brave user - `private window with Tor`
- [ ] New profile.
- [ ] Launch Brave.
- [ ] Choose `File` -> `New private window with Tor`.
- [ ] Confirm you are able to join a 1:1 call with another participant (must use another browser, not just tab/window); copy the URL.
- [ ] Confirm you get `Sorry, this room is full.` error message when joining with another browser from shared call URL.

## New Brave user - `Guest window`
- [ ] New profile.
- [ ] Launch Brave.
- [ ] Choose `File` -> `Guest window`.
- [ ] Load `https://talk.brave.com`.
- [ ] Confirm you are able to join a 1:1 call with another participant (must use another browser, not just tab/window); copy the URL.
- [ ] Confirm you get `Sorry, this room is full.` error message when joining with another browser from shared call URL.

## Responsive design
- [ ] Verify it looks good and works well on Android, both tablets and phones, landscape and horizontal orientations.
- [ ] Constrain the viewport by resizing the window and ensure the "hamburger" menu shows up and works:
   - [ ] Click on the `Support` link and ensure it loads.
   - [ ] Click on the `Account` link and ensure it loads.
   - [ ] Click on the `Plans` link and ensure it loads.
   - [ ] Click on the `Log out` link and ensure it loads and you're logged out.
- [ ] Verify it looks good and works well on iOS (supported versions >= 12.4 and above).

## Dark Mode / Light Mode
- [ ] Using Brave, load `talk.brave.com` in `Light` mode, under `Brave colors`
in `brave://settings`.  Confirm the site's dialog boxes are light-themed.
- [ ] Using Brave, load `talk.brave.com` in `Dark` mode, under `Brave colors` in `brave://settings`.  Confirm the site's dialog boxes are dark-themed.


-----------
## Beta branding
- [ ] For public-beta launch, confirm `beta` branding similar to the logo from https://search.brave.com/ is in place

### Premium user - `Too many recovery attempts`
#### PREREQUISITE: run `Premium user - log in`
- [ ] Confirm after logging in four (4) times via the `https://account.brave.com/account/?intent=recover&product=talk` path, you see `Too many recovery attempts`
- [ ] ~Click on the `Try again` button and confirm the page reloads.~
- [ ] XXX Click on the `Contact support` button and confirm it loads [NEED URL]

### ~~Premium user - `Groupwatch for YouTube`~~
#### ~~PREQUISITE: run `Premium user - log in`~~
- ~~[ ] XXX~~

~~## Premium - `add participants` (temporarily removed)~~
- [ ] Confirm you are able to share the call URL with one (1) other participant, and they are able to join the `1:1` call.
- [ ] Confirm _additional participants_ are **NOT** able to join, and instead see a "Sorry, the room is already full." message.
- [ ] Confirm you are taken to your created room.
- [ ] Confirm the `Add Participants` button and menu items are hidden.

### ~~Sidebar widget~~
- [ ] Verify that the Brave Talk widget appears in the Sidebar by enabling Sidebar in `brave://flags`.
- [ ] Verify you can click on the purple `Start call` button, and can set up a call with audio/video.

### ~~30-day trial~~
- [ ] Verify you can cancel your 30-day trial without being charged.
- [ ] Verify using invalid payment information pops up the `There was a problem with your payment method` dialog, with a `[x]` close widget and an `Edit payment method` button.
- [ ] Verify using valid payment information goes to `checkout.stripe.com` to complete signup.
- [ ] Verify clicking on `Edit payment method` takes you to...TBD
- [ ] Verify you get an email reminder 3 days before the credit card charge.

## ~~New Brave user (no account), Ads _disabled_ - `start call~~`
- [ ] In a new profile or with `Ads` disabled (default), load `talk.brave.com`.
- [ ] Click on the `Start call` button.
- [ ] Click on the `Turn on Rewards` button.
- [ ] Confirm you get the `You can now start a free call` doorhanger, with a CTA to click anywhere on the screen to dismiss/continue with Brave Talk.
- [ ] Click anywhere on the screen.
- [ ] Confirm you can start a call / call is started for you.