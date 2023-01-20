# Expire VPN-order credentials

### Steps:

1. install latest Brave Beta (or Release Candidate) build
1. launch Brave
1. purchase and configure a `BraveVPN` connection via `account.bravesoftware.com`
1. quit Brave (disconnect from `BraveVPN`, if connected)
1. download [expire-tlv2-order.sh](https://bravesoftware.slack.com/files/UTXG0GCAV/F04KR59TAKC/expire-tlv2-order.sh)
1. edit its path to be `cd ~/Library/Application\ Support/BraveSoftware/Brave-Browser-Beta/` and save changes/exit
1. `chmod 0777 expire-tlv2-order.sh` (to make it script-executable on macOS)
1. `./expire-tlv2-order.sh`
1. if it succeeds, it'll return/exit silently
1. you should now have the following files: `Local\ State`, `Local\ State.new`, and something like `Local State.Thu Jan 19 21:34:18 PST 2023`
1. the last file w/timestamp is the original; `Local\ State` and `Local\ State.new` should be identical, as `.new` is copied over to replace the original `Local\ State` file
1. launch Brave
1. click on the `VPN` button in the browser toolbar

### Actual Results:

* prompts user to add `BraveVPN` macOS network config
* after doing so, connects to `BraveVPN`


### Expected Results:

Am expecting to see an appropriate "credentials have expired" message; see bottom note for more detail

Should this be the `Edit payment method` dialog?  ([Figma design](https://www.figma.com/proto/qtMYwoj3JWJO5xzwLt6j2f/Desktop-VPN?node-id=268%3A15947&scaling=min-zoom&page-id=0%3A1))


===== Changes the script makes to `Local\ State`: =====
* sets "expires_at\" to be `current date` + `00:00:00` (is this the same as `orders->expires_at to be yesterdays date` from the testing doc?)
* removes all `unblinded_creds` entries in the list which have a `valid_to` greater than today


--------

According to the [Manipulate SKUs State](https://docs.google.com/document/d/1MD754fRszI7p9UVlryNkCKdw4CFY7cqhjM9ikFBVw14/edit) testing doc, line 11:

`Start Browser, attempt to use VPN, you should not have any valid credentials and the order should be expired, this should cause us to be in expired state.`




