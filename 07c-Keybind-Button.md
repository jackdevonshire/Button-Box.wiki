## Button Type - Keybind

This button type allows you to map a button to a specific keybind(s).

Keypresses can be set to be held for as long or as short as you want. The following is an example of a basic button press (in this example we press CTRL+X)
```json
{
	"Reference": "BTN_4",
	"On": {
		"Type": "Keybind",
		"Action": "ctrl,x",
		"ActionDuration": 0.5,
		"ScreenMessage": [
			"",
			"Pressed",
			"ctrl X",
			""
		],
		"ScreenDuration": 2,
		"Requirements": []
	},
	"Off": null
}
```

We can also make buttons that are held indefinitely until we specify for them to be turned off. We do this by adjusting the `ActionDuration`, which can be:
* `null` - Button indefinitely held
* `0` - Cancels a button hold
* `any positive integer` - Holds a button for X amount of time

Here is an example push to talk button:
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

To see a full list of the allowed key presses, [see this source code](https://github.com/learncodebygaming/pydirectinput/blob/master/pydirectinput/__init__.py) for the pydirectinput module, look for `KEYBOARD_MAPPING`.

**Side Note:** When mapping buttons (not switches) that just press one keybind, it is usually best to map to the **Off** action, if the **Off** action is set to null, when the button is depressed, the display will immediately revert to the default screen message regardless of the **ScreenDuration** you have set up.