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