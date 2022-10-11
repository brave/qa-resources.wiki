# Premium VPN Tests

You should run Brave using `--vmodule="*/vpn/*"=2 --enable-logging=stderr --v=0`

## desktop, sign-up
### Premium user - `sign up`
- [ ] New profile, launch Brave using `--vmodule="*/vpn/*"=2 --enable-logging=stderr --v=0`
- [ ] Open `brave://flags`
- [ ] Set `brave://flags/#skus-sdk` to `Enabled`
- [ ] Set `brave://flags/#brave-vpn` to `Enabled`
- [ ] Shut down Brave
- [ ] Relaunch using the same commandline args
- [ ] Load `account.bravesoftware.com`.
- [ ] Enter basic-authentication credentials and click `Sign in` on the modal dialog
- [ ] Enter a new test/throwaway email address, e.g. [`brave@mailinator.com`](`brave@mailinator.com`)
- [ ] Click on the `Get login link` button.
- [ ] Check for a confirmation email (for e.g. but use your own: `brave@mailinator.com`, can be used with `https://www.mailinator.com/v4/public/inboxes.jsp?to=brave`) and click either the embedded `Confirm your access` button or the link.
- [ ] Confirm the tab opens on `https://account.brave.com/account`.
- [ ] Click on the `Browse plans` button
- [ ] Scroll down to `Brave VPN Subscription`
- [ ] Click on `Buy now`
- [ ] Confirm you are taken to a Stripe checkout page, similar to `https://checkout.stripe.com/pay/cs_test_b....`
- [ ] Fill out valid test data for all fields, using `https://stripe.com/docs/testing#cards`.
- [ ] Ensure the email address used here matches the one on the account page.
- [ ] Click `Subscribe`.
- [ ] Confirm, after some processing time, it automatically redirects and loads `https://account.bravesoftware.com/account/?intent=provision&order_id=7d8c214...`.
- [ ] Click on `Refresh Brave VPN`
- [ ] Confirm there's a message saying `You have active credentials loaded!`
- [ ] Click on the `VPN` button in the toolbar
- [ ] Click on the toggle to `Connect`
- [ ] Confirm you are connected to the VPN and have its IP

# desktop, cancel

## desktop (purchase on `machine 1`) -> desktop (link VPN creds with `machine 2`)
<details>

### `machine 1`

1. install latest `beta`
1. launch Brave
1. open `brave://flags`
1. set/ensure `Enable experimental SKU SDK` is `Enabled`
1. set/ensure `Enable experimental Brave VPN` is `Enabled`
1. click on `Relaunch`
1. confirm the `VPN` button appears in the toolbar
1. load `account.bravesoftware.com`
1. enter basic auth (in 1PW), click `Sign In`
1. enter a new test/throwaway email address, e.g. `something-unique-here@mailinator.com`
1. click on the `Get login link` button
1. Check for a confirmation email (for e.g. but use your own:  `https://www.mailinator.com/v4/public/inboxes.jsp?to=something-unique-here`) and click either the embedded `Confirm your access button` or the link
1. confirm the tab opens `https://account.bravesoftware.com/account`
1. click on `Browse plans`
1. on `https://account.bravesoftware.com/plans/`, scroll down to `Brave VPN Subscription`, and click on `Buy now`
1. confirm you are taken to a Stripe checkout page, similar to `https://checkout.stripe.com/pay/cs_test_b...`
1. fill out valid test data for all fields, using `https://stripe.com/docs/testing#cards`
1. click `Subscribe`
1. click the `VPN` button in the toolbar
1. toggle from `Disconnected` to `Connecting...`
1. click `Allow` to accept the VPN configuration (macOS only)
1. click again on the `VPN` button
1. toggle from `Disconnected` to `Connecting...`
1. confirm via various methods that you are truly VPN-connected 🎉 
</details>

### `machine 2`
<details>

1. install latest `beta`
1. launch Brave
1. open `brave://flags`
1. set/ensure `Enable experimental SKU SDK` is `Enabled`
1. set/ensure `Enable experimental Brave VPN` is `Enabled`
1. click on `Relaunch`
1. confirm the `VPN` button appears in the toolbar
1. load `account.bravesoftware.com`
1. enter basic auth (in 1PW), click `Sign In`
1. enter the same email address you purchased VPN with, on `machine 1`
1. click on the `Get login link` button
1. check for a confirmation email and click either the blurple `Log in to Brave` button or the link below it
1. confirm you land on `https://account.bravesoftware.com/account/`
1. click on the `Refresh Brave VPN` button
1. confirm you see `YOU HAVE ACTIVE CREDENTIALS LOADED!` messaging
1. click on the `VPN` button on the toolbar
1. toggle `Brave Firewall & VPN` from `Disconnected` to `Connected`
1. click on the `Allow` button when prompted by macOS or Windows to add the `Brave Browser Beta` VPN configuration
1. confirm you see all visible `Connected` indicators and states:
    * `green `VPN` status indicator in the `VPN` button, main toolbar
    * OS-appropriate system-level network config added and active
    * clicking on `"hamburger"` menu -> `Brave VPN` -> `VPN` should show `Connected` toggle state/status
1. confirm via various methods[0] that you are truly VPN-connected 🎉 

[0] wireshark, Charles Proxy, Fiddler (Everywhere) etc.

</details>

## Android (purchase) -> desktop (link)
<details>

1. install latest beta
1. launch Brave
1. tap through onboarding
1. tap the 3-dots menu
1. tap `Settings`
1. tap `About Brave`
1. tap `Application version` a bunch of times
1. swipe down and tap on `Developer options`
1. tap `QA Preferences`
1. enter the password (found in 1PWD)
1. tap to toggle `Brave VPN` to `On`
1. tap `Relaunch Now`
1. tap on the 3-dots menu
1. swipe down and tap on `Brave VPN`
1. tap on `Monthly subscription`
(more coming soon...)

</details>
## Android -> iOS
## desktop -> Android
<details>

1. install latest `beta`
1. launch Brave
1. open `brave://flags`
1. set/ensure `Enable experimental SKU SDK` is `Enabled`
1. set/ensure `Enable experimental Brave VPN` is `Enabled`
1. click on `Relaunch`
1. confirm the `VPN` button appears in the toolbar
1. load `account.bravesoftware.com`
1. enter basic auth (in 1PW), click `Sign In`
1. enter a new test/throwaway email address, e.g. `something-unique-here@mailinator.com`
1. click on the `Get login link` button
1. Check for a confirmation email (for e.g. but use your own:  `https://www.mailinator.com/v4/public/inboxes.jsp?to=something-unique-here`) and click either the embedded `Confirm your access button` or the link
1. confirm the tab opens `https://account.bravesoftware.com/account`
1. click on `Browse plans`
1. on `https://account.bravesoftware.com/plans/`, scroll down to `Brave VPN Subscription`, and click on `Buy now`
1. confirm you are taken to a Stripe checkout page, similar to `https://checkout.stripe.com/pay/cs_test_b...`
1. fill out valid test data for all fields, using `https://stripe.com/docs/testing#cards`
1. click `Subscribe`
1. click the `VPN` button in the toolbar
1. toggle from `Disconnected` to `Connecting...`
1. click `Allow` to accept the VPN configuration (macOS only)
1. click again on the `VPN` button
1. toggle from `Disconnected` to `Connecting...`
1. confirm via various methods that you are truly VPN-connected 🎉 
1. [linking desktop credentials to Android steps go here]




Outstanding issue:
* [Allow linking Android-purchased VPN](https://github.com/brave/brave-browser/issues/21972)

</details>

## desktop -> iOS
## iOS -> Android
## iOS -> desktop