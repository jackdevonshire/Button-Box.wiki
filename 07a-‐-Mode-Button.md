## Button Type - Mode

The "Mode" type specifies that we should cycle to the next available configuration. E.g. if we are on a "MS Teams" configuration we have set up, we may move to the "Flight Sim 2020" button configuration.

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