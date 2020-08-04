### Standalone Sync chain

**Create a standalone Sync chain using QR code**

- Clean install
- Go to Settings -> Advanced -> Sync 
- Click on Allow for camera access
- Click on `Start a new sync chain`
- Click on `Add a mobile device`
- Verify QR code loads correctly
- Click on Done
- Verify device is listed correctly 

**Create a standalone Sync chain using Code words**

- Clean install
- Go to Settings -> Advanced -> Sync 
- Click on Allow for camera access
- Click on `Start a new sync chain`
- Click on `Add a computer`
- Verify code words is shown correctly
- Click on Done
- Verify device is listed correctly 

**Create a sync chain when device is offline**

- Clean install
- Disconnect network on device
- Go to Settings -> Advanced -> Sync -> Start a new sync chain
- Make sure erorr message is shown for no network connectivity 

**Remove a sync chain when device is offline**

- Clean install
- Create a sync chain on the device
- Disconnect network on device
- Go to Settings -> Advanced -> Sync -> Remove device
- Make sure erorr message is shown for no network connectivity 

**Remove sync chain on device**

- Create a sync chain on the device
- Go to Settings -> Advanced -> Sync -> Remove device
- Ensure sync chain is removed and goes back to optin page
- Ensure Credentials/Identity is removed on `brave://sync-interals`

### Sync Internals check

**Verify Identity of sync chain**

- Clean install 
- Create a standalone sync chain on the device
- Go to `chrome://sync-internals` copy/make note of `Username` and sync `Client ID` under Identity
- Go to settings and remove the sync chain
- Recreate a standalone sync chain again on the same device
- Verify values are different from the one created in step 3

**Verify Credentials of sync chain**

- Create a standalone sync chain on the device
- Go to `chrome://sync-internals`
- Verify under Credentials in brave://sync-interanls, `Has token` is set to `True`

**Verify Encryption of sync chain**

- Create a standalone sync chain on the device
- Go to `chrome://sync-internals`
- Verify under Encryption heading, 
  - `Encryption Types` lists ```Bookmarks, Preferences, Passwords, Autofill Profiles, Autofill, Autofill Wallet Metadata, Themes, Typed URLs, Extensions, Search Engines, Sessions, Apps, App settings, Extension settings, Dictionary, Favicon Images, Favicon Tracking, Device Info, App List, Arc Package, Printers, Reading List, Send Tab To Self, Wifi Configurations, Web Apps, OS Preferences```
  - `Passphrase Type` is `PassphraseType::kCustomPassphrase`


### Multi-device sync

- Clean install on `Device A`
- Create a sync chain on the device 
- Click on `Add another device`
- Click on `Add a mobile` device
- Scan the QR code on a `Device B`
- Ensure sync chain is created on `Device B` and is listed under devices on `Device A`
- Verify code words is same on both the devices
- Verify `Username` under Identity in `brave://sync-internals` is same on both devices


### Sync Bookmarks 

**Default sync bookmarks**

- Clean install 
- Create a sync chain 
- Click on `Categories`
- Verify Bookmarks sync is enabled by default

