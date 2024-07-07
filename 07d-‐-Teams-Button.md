## Type - Teams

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