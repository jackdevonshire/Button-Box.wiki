This button type allows you to use a Broadlink RM4 Pro device to control IR devices in your house. (RF potentially coming soon).
```json
{
	"Reference": "BTN_2",
	"On": null,
	"Off": {
		"Type": "Broadlink",
		"Action": {
			"SignalType": "IR",
			"Description": "TV Power",
			"Command": "JgBUACQpDBMMHQxPDB4NEwwxDTkOTQwUDE4MJw0ACvMlJwwUDR4LTgwfCxUMMQw7DE0NEwxPCygNAArwJicNEw0eDEwOHgsUDDIMOg1NDRQLTwsoDQANBQ=="
		}
	}

```

The action for this type of button is actually another JSON object. Which contains the `SignalType`, `Description`, `Command`

The `SignalType` can currently only be set to `IR`. The Broadlink RM4 Pro device has RF capabilities, but these have not been integrated with the Button Box yet.

The `Description` simply explains the command that will be sent out. So if you are sending a TV ON command, you might just put "Turn TV On"

The `Command` is a Base64 encoded string containing the IR command to be sent

### How to get the Base64 command code for any device
To get the Base64 command code for a device, find the `tools` folder in this repo, and run the `get_broadlink_ir_code.py` script which will walk you through getting the code. The process is pretty simple:
1. First follow the setup instructions below to get the Broadlink device working
2. Connect to the Broadlink RM4 Pro with it's IP address (ideally configured to be static in your router)
3. Start the Broadlink RM4 Pro IR learning mode
4. Press the desired button on an IR remote
5. Copy the generated code from the script into the button configuration (see above)

## Setup
For this integration to work, you must first setup the Broadlink RM4 Pro device with it's native application
1. Download the Broadlink app and follow the setup instructions
2. Go to the app settings, select your Broadlink device and UNLOCK the device, otherwise this will not work
3. Optional: Set the Broadlink device to have a static IP in your router settings, to avoid unnecessary configuration changes

Finally, add the Broadlink integration to the integrations section, in the following format:
```json
"Integrations": {
	"Broadlink": {
		"DeviceIP": "192.168.x.x"
	}
}
```