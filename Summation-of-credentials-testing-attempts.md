## Summation of credentials-testing attempts

### Goal:

End-to-end testing (as much as possible) of purchasing, configuring, and using `BraveVPN`, particularly credentialing (`expiration`, `cancellation`, `renewal`)

>> **NOTE:** as of yet, none of the following attempts have confidently and reliably helped us test `account.bravesoftware.com` + `VPN` button states, particularly their interplay together (SKU SDK, Guardian credentials, time-limited V2 credentials, `Buy`/`Log in` card, )

#### Test scenarios: https://github.com/brave/qa-resources/wiki/VPN-credentials-test-matrix



Full steps for each, below, are linked to in their __refs__ section

#### Attempt 1: system-clock manipulation
<details>

#### Issue: not a valid test, since Guardian servers compare certs & timestamps

[screenshot of `Buy` / `Already logged in?` dialog]

__refs__:
* https://bravesoftware.slack.com/archives/C021S0FN3V1/p1671483800778609?thread_ts=1671483163.089109&cid=C021S0FN3V1

</details>

#### Attempt 2: Stripe CLI API tool; `Expiration Renewal Flow`
<details>

#### Issues:
* didn't work (for me, yet, but I need to retry); still successfully connects to `BraveVPN` (for an unspecified time - caching)
* even after browser restart, still connected

[screenshot]

__refs__:
* https://docs.google.com/document/d/1287hO7Nb4NqLbBWC-N4p5MEXIpZDVRbSzz9NUZEDU1M/edit#heading=h.l4djo7p9ffwv

</details>

#### Attempt 3: client-side `expires_at` and `unblinded_creds` manipulations in `Local State` (both manually and via shell scripts)
<details>

#### Issues:
* still successfully connects to `BraveVPN` (for an unspecified time - caching)

[screenshot]

__refs__:
* https://github.com/brave/qa-resources/wiki/Expire-VPN-order-credentials
* https://docs.google.com/document/d/1MD754fRszI7p9UVlryNkCKdw4CFY7cqhjM9ikFBVw14/edit

</details>

#### Attempt 4: expire client side by setting `expiration`'s (`Local State`) value to be in the past
<details>

#### Issues:
* only a single test - can we modify to also cover days 31, 32 of credentials?

[screenshot]

__refs__:
* https://bravesoftware.slack.com/archives/C021S0FN3V1/p1674594148713659?thread_ts=1674055000.497429&cid=C021S0FN3V1

</details>

#### Attempt 5: server-side credentials expiration
<details>

Ben set the `expired_at` date to {today, yesterday} on the SKUs server backend

#### Issues:
* credentials not expired on `account.bravesoftware.com`
* still successfully connects to `BraveVPN` (for an unspecified time - caching)
* won't scale / not self-service

[screenshot]

__refs__:
* tested via Slack PM with Ben, so no public log to point the team to, but he can resummarize the attempt, if need-be

</details>
