# Serverside Configuration

I've designed this to be as customisable as possible, which unfortunately sacrifices the simplicity of the configuration a bit, it should hopefully still be pretty reasonable to get the button box setup and working how you want it to.

Here's how the configuration generally looks
```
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
```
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
```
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

```
{
	"Reference": "BTN_1",
	"On": {
		"Type": "Mode",
		"Requirements": []
	},
	"Off": null
},
```

### Type - Method
### Type - Keybind
### Requirements
How reqs work etc etc
### Screen Messages
Keeping on forever until flipped off etc etc
