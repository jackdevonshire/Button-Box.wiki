This button uses a custom service to hook into Microsoft Flight Simulator 2020's Sim Connect API, allowing for data to be set and retrieved from the game. This is quite limited currently, but if I find ways to expand it I will.
```json
{
	"Reference": "BTN_5",
	"On": null,
	"Off": {
		"Type": "MSFlightSim",
		"Action": "spoilers_on"
	}
},
```

Available Display Actions:
* `display_altitude` - Displays the airplanes realtime altitude
* `display_airspeed` - Displays the airplanes realtime airspeed
* `display_verticalspeed` - Displays the airplanes realtime vertical airspeed

Available Control Actions:
* `flaps_increase`
* `flaps_decrease`
* `spoilers_on`
* `spoilers_off`