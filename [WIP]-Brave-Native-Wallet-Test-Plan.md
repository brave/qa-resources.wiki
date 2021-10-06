# Native Crypto Wallet on Desktop

<details>
<summary><b>Test Plan</b></summary>

<h2>Wallet Discovery</h2>
<br/>

<details>
	<summary><b>Browser Menu</b></summary>

* Verify selecting "Wallet" from menu navigates to `brave://wallet` on a clean profile

  * [ ] Linux
  * [ ] Windows
  * [ ] macOS

</details>

<details>
	<summary><b>Web UI Navigation</b></summary>
	<br/>

* Verify navigation bar reads "Wallet" instead of "Crypto Wallets"
  - [ ] Linux
  - [ ] Windows
  - [ ] macOS

</details>

<details>
	<summary><b>User Navigation(Wallet Routing)</b></summary>
	<br/>

* Verify router paths work for Crypto Wallet by deep linking to wallet features

  <ul> If Wallet is not created, should be able to route to <code>brave://wallet/onboarding</code> or <code>brave://wallet/restore-wallet</code>

  * [ ] Linux
  * [ ] Windows
  * [ ] macOS
  </ul>
  <br>

  <ul> If Wallet is locked, should be able to route to <code>brave://wallet/unlock</code> or `brave://wallet/restore-wallet</code>

  * [ ] Linux
  * [ ] Windows
  * [ ] macOS
  </ul>
  <br/>

  <ul> If Wallet is unlocked,verify default route is set to <code>brave://wallet/portfolio</code>

  * [ ] Linux
  * [ ] Windows
  * [ ] macOS
  </ul>
  <br/>

</details>

<h2>Onboarding</h2>

<details>
	<summary><b>New User onboarding</b></summary>
	<br/>

<details>
	<summary>Wallet Creation</summary>


* Verify selecting Wallet from menu opens `brave://wallet/crypto/onboarding` and provides two options for `Get Started` and `Restore`
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Get Started` prompts to set up a password for wallet
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify Password check works fine (Check should be for min 7 char & number & special characters)
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Continue` button only enables when password and confirm password both match and satisfies the min criteria
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Backup Wallet message` is shown once wallet is created
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Skip` on `Backup Wallet` screen takes directly to `brave://wallet/crypto/portfolio`
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

</details>

<details>
	<summary>Default Wallet Notification</summary>

* Verify default wallet notification is shown above the portfolio balance when `MetaMask` or `Deprecated Crypto Wallet Extension` is set as default
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify default wallet notification is removed when user clicks on `Dismiss`. Reloading the page prompts again
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

</details>

<details>
	<summary>Wallet Backup</summary>

* Verify `Continue` button on `Backup Wallet` screen only enables when user selects the checkbox
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Copy` button on the Recovery phase screen copies the seed words to clipboard
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify user is able to click on keywords to arrange it according to the seed word list 
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify user is auto-redirected to portfolio page once seed words are verified
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify if the user skips backup after creating wallet, a persistent banner is shown on Portfolio/Accounts page
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify able to dismiss the backup wallet message. Reloading page brings it back
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS


</details>

</details>

<details>
	<summary><b>MetaMask Migration</b></summary>

* Verify when MM is installed, opening `brave://wallet/crypto/onboarding` shows an `Import from MetaMask` button on the welcome screen
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify `Import` button only enables when you enter the MM password and enter Brave Wallet password satisfying the min password criteria
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify an error is shown if MM password is weak and doesn't meet the Brave Wallet Password requirements when user checks the `Use the same password` checkbox
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify same password can be used if previously set MM password meets the Brave Wallet password requirement
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify once MM wallet is imported, Backup Wallet Message is shown for user to back up seed words
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify same wallet from MM is restored when imported during onboarding
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify all existing transactions are retained when a MM wallet is imported into Brave Wallet
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

</details>

<details>
	<summary><b>Crypto-Wallet Migration</b></summary>
	<br/>

</details>

<details>
	<summary><b>Account Recovery</b></summary>
	<br>

* Account Recovery using MM secret code
* Account Recovery using CW 12 word seed
* Account Recovery using CW 24 word seed

</details>

<h2>Portfolio</h2>


<details>
	<summary><b>Graph Time scales</b></summary>

</details>

<details>
	<summary><b>Assets</b></summary>

</details>

<details>
	<summary><b>Add Assets</b></summary>

</details>

<h2>Network Selection</h2>

<details>
	<summary><b>Default networks</b></summary>

</details>

<details>
	<summary><b>Custom RPC</b></summary>

</details>

<h2>Asset Details</h2>

<details>
	<summary><b>Account Holdings</b></summary>

</details>

<details>
	<summary><b>Add Accounts</b></summary>

</details>

<details>
	<summary><b>Custom Tokens</b></summary>
</details>


<h2>Widget</h2>


<details>
	<summary><b>Buy</b></summary>

</details>

<details>
	<summary><b>Sell</b></summary>

</details>

<details>
	<summary><b>Swap</b></summary>

</details>

<h2>Accounts</h2>
<br/>

<details>
	<summary><b>Add Account (Create)</b></summary>

</details>

<details>
	<summary><b>Import Account(Secondary)</b></summary>
	<br>
	<ul>Import via JSON</ul>
	<ul>Import via Private Key</ul>

</details>

<details>
	<summary><b>Hardware Wallets</b></summary>

</details>

<h2>Crypto Panel</h2>

<details>
	<summary><b>Onboarding</b></summary>

</details>

<details>
	<summary><b>Login</b></summary>

</details>

<details>
	<summary><b>User Navigation(Wallet routing)</b></summary>
	<br/>
	<ul>Wallet created</ul>
  <ul>Wallet not created</ul>

</details>

<details>
	<summary><b>Default State and Interactions</b></summary>

</details>

<details>
	<summary><b>Web3 Connection</b></summary>

</details>

<details>
	<summary><b>Wallet Auto-lock</b></summary>
	
</details>

<details>
	<summary><b>Wallet Unlock</b></summary>

</details>

<h2>Dapp Detection</h2>

<details>
	<summary><b>Single Account detection</b></summary>

</details>

<details>
	<summary><b>Multiple Account detection</b></summary>

</details>

<h2>Transactions</h2>

<details>
	<summary><b>Type-0 Transactions</b></summary>

</details>

<details>
	<summary><b>Type-2 Transactions (EIP-1559)</b></summary>

</details>

<details>
	<summary><b>Single Transactions</b></summary>

</details>

<details>
	<summary><b>Multiple Transactions</b></summary>

</details>

<h2>Miscellaneous Checks</h2>

<details>
	<summary><b>Proxy Calls to backend</b></summary>

</details>

<details>
	<summary><b>Phishing detection</b></summary>

</details>

<details>
	<summary><b>Extensions Comparison</b></summary>

</details>

<details>
	<summary><b><code>window.ethereum</code> access via Private/Tor/Guest window</b></summary>

</details>

<details>
	<summary><b>Wallet Settings</b></summary>

* Verify `brave://settings/wallet` loads Wallet settings
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify clicking on `settings` on the default wallet notification loads `brave://settings/wallet` in a new tab
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify selecting `Brave Wallet` as default DApp provider automatically removes the default wallet notification on the wallet page
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify default auto-lock value is set to 5 mins in `brave://settings/wallet`
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS

* Verify default auto-lock time doesn't reset when page is reloaded after changing the value
	* [ ] Linux
	* [ ] Windows
	* [ ] macOS
	
</details>

</details>

---------
# Native Crypto Wallet on Android

<details>
<summary><b>Test Plan</b></summary>

Test plan items TBA

</details>

---------
# Native Crypto Wallet on iOS

<details>
<summary><b>Test Plan</b></summary>

Test plan items TBA

</details>