## Button Type - Method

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
