**Test Plan (All platforms)**

* Verify upgrade shows Binance widget on the new tab page
* Verify widget doesn't show on Private/Guest/Tor windows
* Verify able to sign up on Binance using the referral link from the widget
* Verify any transaction that goes through the widget uses the referral link(just check the URL that opens in same tab or check headers for the referral?)
* Verify existing user account on Binance works fine the widget
* Verify 2 Binance account doesn't cause the widget to break (Sign up using the widget, logout and login with a second account, the widget should pick up the new login and work)
* Verify account balance is shown correctly on the widget 
* Verify clearing browser data doesn't disconnect the widget 
* Verify disable/enable widget doesn't lose connect state

-------

**Desktop**

* Verify multiple browser profiles doesn't affect the widget usage on each of them
* Verify widget is shown correctly irrespective of browser size
* Verify disable/enable widget from setting doesn't disconnect the active user account
* Verify any account transaction updates the widget automatically with balance (2 windows, one new tab with widget and second window where the transaction happens )
* Verify setup fails when either an invalid API Key or secret key is entered
* Verify able to complete the setup successfully even after multiple failed attempts to connect API Key

-----

**Mobile**

* Verify device orientation doesn't hide the widget in new tab
* Verify widget doesn't conflict with Binance app(if installed) once signed in
