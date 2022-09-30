# Premium VPN Tests


## desktop (purchase on `machine 1`) -> desktop (link VPN creds with `machine 2`)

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
1. (link desktop to desktop steps here)

### `machine 2`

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
1. enter the same email address you purchased VPN with, on `machine 1`
1. click on the `Get login link` button


## Android (purchase) -> desktop (link)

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