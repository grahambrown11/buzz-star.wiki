Integrate Buzz* with a webpage, your CRM for example. Setting your webpage in the `Allow API From` setting will automatically load the API onto the page as `window.buzzApi`. 

## API

The API is asynchronous, actions do not get responses you need to set a callback to receive events.
There are 1 of 2 ways to set the callback, you can use the `setCallback` function or create an options object with the callback.
The `buzzApiOptions` can have 2 parameters: `callback` and `loaded`. The `callback` is used for the events from Buzz* and the `loaded` is used for knowing when the `buzzApi` is loaded and ready to use. The approach of using the `buzzApiOptions` is better as you don't have to wait or poll for the API to be loaded.

An example of how use the API can be found in the [api-examples folder](https://github.com/grahambrown11/buzz-star/tree/master/api-example).

| Function | Detail |
| :-- | :-- |
| setCallback(cb) | To receive events from Buzz* supply a function with 1 parameter: event, see the Events table below |
| ping() | Check if the Buzz* extension is alive will receive a `pong` event |
| login() | Only applicable when `Auto Login` setting is not checked/on this will login/connect to the SIP Servers |
| dial(phoneNumber) | Calls to the provided `phoneNumber` |
| answer() | In response to the `incoming-call` event you can answer the call |
| sendSettings(settings) | In reply to the `get-settings` event to supply the SIP Server settings. See the [settings format](#settings-format) bellow. |


## Events

All events have an `action` property to determine what type of event it is and may have other properties depending on the event as described below:

| Event | Detail |
| :-- | :-- |
| _{<br/>&nbsp;&nbsp;action: 'pong'<br/>}_ | When the `ping` action is sent Buzz* sends this `pong` action |
| _{<br/>&nbsp;&nbsp;action: 'error', <br/>&nbsp;&nbsp;error: 'The Error...'<br/>}_ | When there is an error performing an action, the `error` property contains the error |
| _{<br/>&nbsp;&nbsp;action:&nbsp;&nbsp;'incoming&#8209;call', <br/>&nbsp;&nbsp;cli: '123...'<br/>}_ | When there is new incoming call the Caller Line Identity/Callers Number is supplied in the `cli` property |
| _{<br/>&nbsp;&nbsp;action: 'get-settings'<br/>}_ | Form the Buzz* settings a `Load from API` button will appear and this event is sent to request the settings, see `sendSettings` API function above |

## Settings Format
```
{
  "sip_1": {
    "host": "",
    "extension": "",
    "password": ""
  },
  "sip_2": {
    "host": "",
    "extension": "",
    "password": ""
  }
}
```
