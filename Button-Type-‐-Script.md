The "Script" button `Type` allows you to create custom methods in Python, allowing you to run custom scripts or programs with the press of a button. It is a bit hard to explain in a wiki, but the source has a pretty good example of this button type. If we look at the example configuration
```json
{
	"Reference": "BTN_2",
	"On": null,
	"Off": {
		"Type": "Script",
		"Action": "show_time_example"
	}
}
```

We can see that inside [this source file](https://github.com/jackdevonshire/Button-Box/blob/main/src/server/user_scripts.py) we have a custom class for running these scripts. There is a dictionary at the top where we store the reference to each of the custom functions, in this case we have a reference for the "show_time_example" `Action`, that makes it run the `self.__show_time_example` method. You can look at the code comment here for a more detailed explanation.

**IMPORTANT**: When using the `Script` button type, you should **always** run them on the `Off` event. Any button event cancels a currently running script, so if you press and release a button it will start to run that function, and then on the depress it will immediately stop running it.