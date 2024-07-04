# Client Configuration

The client configuration is pretty simple, and will need to be setup for the Button Box to work properly. Log back into the Raspberry Pi for this step, hopefully this will be the last time you need to connect a keyboard and monitor to the Raspberry Pi.

# Config Example
```py
from gpiozero import Button

# The Local IP Address of the machine hosting the Python Flask Server
HOST_IP = ""

# This should match the servers auth token
AUTH_TOKEN = ""

# All the buttons. The key is the button reference (customisable), the value is the GPIO pin for that button
BUTTONS = {
    "BTN_1": Button(14),
    "BTN_2": Button(15),
    "BTN_3": Button(18),
    "BTN_4": Button(23),
    "BTN_5": Button(24),
    "BTN_6": Button(25),
    "BTN_7": Button(8),
    "BTN_8": Button(7),
    "BTN_9": Button(12),
    "BTN_10": Button(16),
    "SWITCH_1": Button(17),
    "SWITCH_2": Button(27),
    "SWITCH_3": Button(22),
    "SWITCH_4": Button(10),
    "SWITCH_5": Button(9),
    "PROTECTED_1": Button(5),
    "PROTECTED_2": Button(6),
    "PROTECTED_3": Button(13),
    "PROTECTED_4": Button(19)
}
```

Your config should look like the above. We only really care about the following two parameterS:
* `HOST_IP` - Set this to the IPV4 address of the machine you want the Button Box to be controlling. Ideally you will make this IP address static by reserving it for that specific machine on your router
* `AUTH_TOKEN` - This should be a password shared between the client and the server that is used to authenticate all calls between the two, the same parameter exists in the server side configuration and these two MUST match for the button box to work

We don't need to worry about the `BUTTONS` config, if you've followed this guide correctly this should just work. Each button essentially has a string reference used over the API that is shared between the client and server side configuration, and the client configuration maps this string reference to a  GPIO button number so we know the state of each button at any given time.