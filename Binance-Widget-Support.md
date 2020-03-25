### Test Plan (Initial implementation)

- [ ] Verify Binance widget is stacked behind Rewards widget on a clean install profile
- [ ] Verify clicking on Binance widget brings it into focus and backgrounds Rewards widget 
- [ ] Verify you are able to hide Binance widget from NTP by clicking on the drop-down arrow and selecting `Hide`
- [ ] Verify you are able to hide/show Binance widget via dashboard settings
- [ ] Verify bringing Binance widget into the foreground and restarting browser retains Binance widget as the foreground widget
- [ ] Verify clicking on `Buy` opens the landing page in a new tab 
- [ ] Verify correct asset name is shown in the landing page for both Fiat and Crypto asset
- [ ] Verify landing page uses correct ref code
- [ ] Verify new user account creation on landing page auto-populates the ref code and is not editable
- [ ] Verify for an existing session on `https://binance.com`, landing page doesn't ask for login
- [ ] Verify for an existing session on `https://binance.com` and `https://binance.us`, landing page uses the correct session to buy assets on 
- [ ] Verify invalid input (text/special characters) are not permitted in Fiat asset field on the widget
- [ ] Verify only 2 decimal values are used for Fiat currency field on the landing page
- [ ] Verify you are able to make a successful purchase of Crypto asset from the landing page
- [ ] Verify Binance widget is not listed on NTP for Japanese install