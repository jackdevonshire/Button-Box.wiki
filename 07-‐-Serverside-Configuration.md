# Serverside Configuration

I've designed this to be as customisable as possible, which unfortunately sacrifices the simplicity of the configuration a bit, it should hopefully still be pretty reasonable to get the button box setup and working how you want it to.

Here's how the configuration generally looks
```json
{
	"AuthenticationToken": "TEST",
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

First let's double check that the `AuthenticationToken` matches the `AUTH_TOKEN` of the client configuration we setup earlier, if these don't match, the button box won' work.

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

Below we have examples of the different button action types and what you can do with them.

### Type - Mode

The "Mode" type specifies that a button should switch the button box to using a different configuration, this loops through all of the available configurations in the main JSON config for the server. E.g. we may switch from "Main Configuration" to "KSP Game" to "Teams Meeting" to make buttons do different things. Here is an example where when BTN_1 is pressed, the mode is changed.

```json
{
	"Reference": "BTN_1",
	"On": {
		"Type": "Mode",
		"Requirements": []
	},
	"Off": null
},
```

### Type - Command

This button type allows you to map a button press to a specific command prompt command. In the below example you can see this being used to open chrome to a specific website.
```json
{
	"Reference": "BTN_4",
	"On": null,
	"Off": {
		"Type": "Command",
		"Action": "start chrome -o https://jackdevonshire.co.uk",
		"Requirements": []
	}
},
```


### Type - Keybind

This is probably going to be the most used button type, but it allows mapping a button on the button box to a specific key press (pending support for multiple key presses)

Keypresses can be set to be held for as long or as short as you want. The following is an example of a basic button press (in this example we press the X button to set the thrust of a rocket in KSP to the minimum value)
```json
{
	"Reference": "BTN_4",
	"On": {
		"Type": "Keybind",
		"Action": "x",
		"ActionDuration": 0.5,
		"ScreenMessage": [
			"",
			"THRUST",
			"Minimum",
			""
		],
		"ScreenDuration": 2,
		"Requirements": []
	},
	"Off": null
},
```

In the above example, we can see that the `ActionDuration` is set to 0.5, so the keypress will be held down for 0.5 seconds and then released.

As another example, let's say that "shift" is the push to talk button in a specific game. We can map a button or a switch for this
```json
{
	"Reference": "BTN_6",
	"On": {
		"Type": "Keybind",
		"Action": "shift",
		"ActionDuration": null,
		"ScreenMessage": [
			"",
			"Talking",
			"",
			""
		],
		"ScreenDuration": null,
		"Requirements": []
	},
	"Off": {
		"Type": "Keybind",
		"Action": "shift",
		"ActionDuration": 0,
		"ScreenMessage": [
			"",
			"Stopped Talking",
			"",
			""
		],
		"ScreenDuration": 2,
		"Requirements": []
	}
}
```
Here we can see that when we press the button, or turn on the switch the "shift" button is activated with the `ActionDuration` set to null. When the `ActionDuration` is null, the action is performed indefinitely until it is cancelled, so the key is held down. The same concept applies to `ScreenDuration` which we will go through later.

To stop the action, when the button is depressed or the switch is flicked back off, the `ActionDuration` for the same key "shift" is set to zero, so that cancels the key press. Essentially `null` means "do something indefinitely" and `0` means "stop doing something" in the context of this configuration.

**Multiple keypresses are supported**, simply separate the keys with a comma e.g `"Action": "ctrl,shift"`.

To see a full list of the allowed key presses, [see this source code](https://github.com/learncodebygaming/pydirectinput/blob/master/pydirectinput/__init__.py) for the pydirectinput module, look for `KEYBOARD_MAPPING`.

**Side Note:** when mapping buttons (not switches) that just press one keybind, it is usually best to map to the **Off** action, if the **Off** action is set to null, when the button is depressed, the display will immediately revert to the default screen message regardless of the **ScreenDuration** you have set up.

### Type - Teams

This button type allows you to map buttons to do specific actions in the Microsoft Teams desktop app. E.g.
```json
{
	"Reference": "BTN_5",
	"On": null,
	"Off": {
		"Type": "Teams",
		"Action": "settings",
		"Requirements": []
	}
},
```

The full list of actions is:
* settings
* help
* close
* endcall
* togglemute
* togglevideo
* togglehand
* acceptscreenshare
* declinescreenshare
* admitfromlobby
* openchat


### Type - Method

The "Method" button `Type` is the most complex of them. This allows you to create custom methods in Python, allowing you to run custom scripts or programs with the press of a button. It is a bit hard to explain in a wiki, but the source has a pretty good example of this button type. If we look at the example configuration
```json
{
	"Reference": "BTN_2",
	"On": null,
	"Off": {
		"Type": "Method",
		"Action": "show_time_example",
		"Requirements": []
	}
}
```

We can see that inside [this source file](https://github.com/jackdevonshire/Button-Box/blob/main/src/server/user_scripts.py) we have a custom class for running these scripts. There is a dictionary at the top where we store the reference to each of the custom functions, in this case we have a reference for the "show_time_example" `Action`, that makes it run the `self.__show_time_example` method. You can look at the code comment here for a more detailed explanation

**Note:** When you want a user script to return a display message, it should always be in the "Off" action of a button configuration, this is because if it is in the "On" action, the message it returns will immediately be overridden with the default message when the "Off" action is triggered.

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
