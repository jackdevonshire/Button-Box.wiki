This button type allows you to control your TP-Link Tapo devices through an unofficial API (https://github.com/fishbigger/TapoP100).
```json
{
	"Reference": "BTN_2",
	"On": null,
	"Off": {
		"Type": "Tapo",
		"Action": {
			"DeviceType": "plug",
			"DeviceIP": "192.168.1.74",
			"Action": "on"
		}
	}
},
```

The action for this type of button is actually another JSON object. Which contains the `DeviceType`, `DeviceIP`, `Action`

The `DeviceType` can currently only be set to `plug`. In future I may expand support to other devices such as bulbs etc.

The `DeviceIP` specifies the IP of the Tapo device on your network, for best results you should ensure this IP is static for each Tapo device.

The current allowed `Action`'s are:
* `on` - Turns the plug on
* `off` - Turns the plug off
* `get_status` - Displays whether the plug is on or off

## Setup
For this integration to work, you must ensure that you provide your Tapo app email address and password in the `Tapo` section of the integrations configuration, e.g.
```json
"Integrations": {
	"Tapo": {
		"TapoAppEmail": "john@example.com",
		"TapoAppPassword": "passwordhere"
	}
}
```