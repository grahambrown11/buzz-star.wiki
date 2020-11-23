A WebRTC Phone for making calls from Google Chrome™, Chromium and Chromebook™ using Asterisk - the Open Source Communications Software.

[![Get](https://developer.chrome.com/webstore/images/ChromeWebStore_Badge_v2_206x58.png)](https://chrome.google.com/webstore/detail/buzz-for-google-chrome/hkpciegbnpmpbpodnloafnoinjpbmakp?hl=en-GB)

![Buzz* Image](https://user-images.githubusercontent.com/771817/99971762-4f1c2e00-2da6-11eb-94a9-0325f191ab7e.png)

### Settings:
![Buzz* Settings Image](https://user-images.githubusercontent.com/771817/99971820-62c79480-2da6-11eb-8c75-ee6d9787b06b.png)

* **Server Host** - Domain Name or IP of Asterisk
* **Server Port** - (Optional) WebSocket Port (8089 is the Asterisk default)
* **Server Path** - (Optional) WebSocket Path (/ws is the Asterisk default)
* **Server Extension** - Extension/User
* **Server Password** - Password for the Extension/User
* **Server STUN/TURN** - (Optional) STUN or TURN Server config _(Please note: this feature has not been tested)_
* **Auto Login** - When enabled the extension will register on startup else an option to manually login will show on the popup
* **Allow API From** - Specify a page url to enable the BuzzApi this is meant for a CRM type integration that automatically calls/answers Buzz*
* **Handle Tel Links** - When enabled links on webpages containing the 'tel:' prefix will populate the number in Buzz*
* **Media Input** - (Optional) Which microphone to use (will use the computer default when "Default")
* **Media Output** - (Optional) Which speaker to use (will use the computer default when "Default")

### Asterisk Notes
Asterisk WebRTC instructions can be found on the [Asterisk Wiki](https://wiki.asterisk.org/wiki/display/AST/Configuring+Asterisk+for+WebRTC+Clients)

Please note as Chrome only supports media to secure websites Asterisk needs to be configured with TLS.
