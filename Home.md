A WebRTC Phone for making calls from Google Chrome™, Chromium and Chromebook™ using Asterisk - the Open Source Communications Software.

[![Get](https://raw.githubusercontent.com/grahambrown11/buzz-star/master/chrome_web_store.png)](https://chrome.google.com/webstore/detail/buzz-for-google-chrome/hkpciegbnpmpbpodnloafnoinjpbmakp?hl=en-GB)

![Buzz* Image](https://user-images.githubusercontent.com/771817/99971762-4f1c2e00-2da6-11eb-94a9-0325f191ab7e.png)

### Settings:
![Buzz* Settings Image](https://user-images.githubusercontent.com/771817/104377244-dc6e3a00-552e-11eb-89f8-6757efa3eb80.png)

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
* **Media Output** - (Optional) Which speaker to use for calls (will use the computer default when "Default")
* **Ring Output** - (Optional) Which speaker to use for incoming call ringtone (will use the computer default when "Default")

### Asterisk Notes
Asterisk WebRTC instructions can be found on the [Asterisk Wiki](https://wiki.asterisk.org/wiki/display/AST/Configuring+Asterisk+for+WebRTC+Clients)

Please note as Chrome only supports media to secure websites Asterisk needs to be configured with TLS.
