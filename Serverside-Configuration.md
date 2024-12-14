# Serverside Configuration

I've designed this to be as customisable as possible, which unfortunately sacrifices the simplicity of the configuration a bit, it should hopefully still be pretty reasonable to get the button box setup and working how you want it to.

Here's how the configuration generally looks
```json
{
        "ButtonBoxHostIP": "192.168.0.0",
	"Integrations": {
		"Tapo": {
			"TapoAppEmail": "tapoappemail",
			"TapoAppPassword": "tapoapppassword"
		}
	},
	"Configurations": [
		{
			"Id": 1,
			"Description": "Main Configuration",
			"DefaultScreenMessage": [
				"---",
				"Current Config:",
				"Main",
				"---"
			],
			"Buttons": [
				{
					"Reference": "BTN_1",
					"On": {
						"Type": "Mode",
						"Requirements": []
					},
					"Off": null
				}
			]
		}
	]
}
```

First let's make sure that the `ButtonBoxHostIP` is set to the correct IP, this should be the local IP address of your Raspberry Pi. When the button box first starts it will ask you to run the flask server on your local machine (the server code), which in turn sends an API request to the box giving it our local machines IP address so that they can both communicate with each other. If after running the server on your machine, the button box display doesn't change, you may have the wrong IP address.

## Setting Up A Configuration

We don't want the button box to just be able to work in one setting, we may want the buttons to do different things if we are in a teams meeting, or control different aspects of different games - notably I created this to control rockets on Kerbal Space Program.

We can add a new configuration by just adding it to the `Configurations` list in the JSON file, like so:
```json
{
	"Id": 1,
	"Description": "Main Configuration",
	"DefaultScreenMessage": [
		"---",
		"Current Config:",
		"Main",
		"---"
	],
	"Buttons": []
}
```

It's important that configuration Id's are unique! In the above example you will see that we also have a default screen message, which is the default message that shows on the button box LCD screen when in that configuration.

## Setting Up Buttons

Each button configuration follows a pretty standard format
```json
{
	"Reference": "BTN_1",
	"On": null,
	"Off": null
},
```

We have the button reference which should match the same button reference in the client configuration, then we have an On and Off field, corresponding to what to do when the button is switched on / off.

### Custom Display Times
Each button action has a `ScreenMessage` which is a list of four strings representing the four lines of the LCD display, you will have noticed the `ScreenDuration` field. This works exactly the same as the `ActionDuration` as explained in previous examples.

When `ScreenDuration` is set to `null`, it will display on the screen indefinitely until another button press overrides the display message. On the other hand, when `ScreenDuration` is set to `0` for a specific action, the screen will immediately revert back to the `DefaultScreenMessage` for that configuration.

### Custom Requirements
You will have noticed in the above example that each button has a `Requirements` field, usually this will be an empty list, but we can add requirements for a button to be activated. Here is an example for an abort mission button in Kerbal Space Program
```json
{
	"ButtonReference": "PROTECTED_3",
	"RequiredState": "On",
	"ErrorMessage": [
		"",
		"Error",
		"Abort Unarmed",
		""
	]
}
```
Deciphering this, the requirement is saying that the `PROTECTED_3` button must be in the `On` state to trigger the specific action, otherwise we display the `ErrorMessage` for 2 seconds.

Here is a full example for the above requirement, where we can see the button for arming the abort mode, and then the button for actually aborting the mission
```json
{	
	"Reference": "PROTECTED_3",
	"On": {
		"Type": "Keybind",
		"Action": "",
		"ActionDuration": 0.5,
		"ScreenMessage": [
			"----",
			"ABORT",
			"ARMED",
			"----"
		],
		"ScreenDuration": null,
		"Requirements": []
	},
	"Off": {
		"Type": "Keybind",
		"Action": "",
		"ActionDuration": 0,
		"ScreenMessage": [
			"----",
			"ABORT",
			"ARMED",
			"----"
		],
		"ScreenDuration": 0,
		"Requirements": []
	}
},
{
	"Reference": "PROTECTED_4",
	"On": {
		"Type": "Keybind",
		"Action": "1",
		"ActionDuration": 0.5,
		"ScreenMessage": [
			"============",
			"DANGER",
			"ABORTING",
			"============"
		],
		"ScreenDuration": null,
		"Requirements": [
			{
				"ButtonReference": "PROTECTED_3",
				"RequiredState": "On",
				"ErrorMessage": ["", "Error", "Abort Unarmed", ""]
			}
		]
	},
	"Off": {
		"Type": "Keybind",
		"Action": "1",
		"ActionDuration": 0,
		"ScreenMessage": [
			"DANGER",
			"ABORTING",
			"ABORTING",
			"DANGER"
		],
		"ScreenDuration": 0,
		"Requirements": []
	}
}
```
## Integrations
Integrations allow for you to provide access details for any integrations the Button Box has. For example, you can provide it with the email address and password to the Tapo app, which will enable you to use the button box to control Tapo smart plugs.

Current Integrations:
* Tapo PXX Smart Plugs