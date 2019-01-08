# Device combinations

Devices:
* Battery (1 or more)
* Inverter/charger (0 or 1)
* Charger (0 or more)
* Inverter (0 or more)
* Solar charger (0 or 1)
  * data from multiple panels is aggregated by systemcalc

Solar-charger: box that is present when there are one or more Solar-charger installed. Data is already available from System-calc: the total power coming from solar. Data to be shown is output power (/Dc/Pv/Power), and the output current (/Dc/Pv/Current).

# Inverter/charger

Inverter/charger, inverter and charger cases:

* If you have an inverter/charger, and more inverters: 
  * HTML5 app can ignore the extra inverters, no need to draw an extra box. AC Loads and DC Loads data will still be OK; since systemcalc takes care of that.
* If you have an inverter/charger, and more chargers:
  * HTML5 app can ignore the extra chargers: no need to draw an extra box. All other data (battery, AC loads, DC loads) will still be OK, since systemcalc takes care of that.
* No inverter/charger:
  * show charger element(s) when there is/are charger(s)
    * On/Off switch, and show state (Off, Bulk, Absorption, and-so-forth). And show output current, 1 for a single output charger, and 3 for a three output charger.
  * show inverter(s) when there is/are inverter(s).
    * On/Off/Eco switch (?). MVA to check with sales. And it shows state (Off, Inverting, Error, And-so-forth)
  * How to determine they are there is yet to be defined (and probably needs to be implemented) in systemcalc.
* Shore power input limit: box is shown when there is a inverter/charger and/or when there is a charger that supports an AC Input current limit. When both are there; the configured limit applies to the inverter/charger. It’s a not at all common use case; no need to fix.

# Battery

/Batteries path provided by systemcalc in the following format:
```
{
  "value": [
    {
      "current": 1.10000002384,
      "name": "Skylla-i 24/100 (3) #0",
      "voltage": 26.4200000763,
      "active_battery_service": false,
      "id": "com.victronenergy.charger.socketcan_can0_di10_uc15639:0"
    },
    {
      "current": 0,
      "name": "Skylla-i 24/100 (3) #1",
      "id": "com.victronenergy.charger.socketcan_can0_di10_uc15639:1",
      "active_battery_service": false,
      "voltage": 26.4200000763
    }
    {
      "soc": 100,
      "active_battery_service": true,
      "temperature": 30,
      "power": 261.213989258,
      "current": 8.10000038147,
      "instance": 256,
      "state": 1,
      "voltage": 26.9399986267,
      "id": "com.victronenergy.battery.ttyO0",
      "name": "BMV-700"
    },
    {
      "current": 1.10000002384,
      "voltage": 26.3899993896,
      "name": "Skylla-i 24/100 (3) #0",
      "active_battery_service": false,
      "id": "com.victronenergy.charger.socketcan_can0_di2_uc15644:0"
    }
  ]
}
```

# Custom names (labels)

* Most devices can be given a name by the installer.
* On D-Bus they are available on the /CustomName path.
* Documentation is here:
  * https://github.com/victronenergy/venus/wiki/dbus#generic-paths
https://www.victronenergy.com/live/open_source:ccgx:d-bus#object-paths
* Logic to use: if there is a Custom name: show it. If not, and there is only one battery, show Battery when its /0, and show Starter battery when its channel /1.

# What to hide on split screens

When going to smaller screen sizes; data can be hidden and/or shown less nicely.
Data that can be hidden, in order of importance:

* Battery
  * main 
  * others if enough space
* AC loads
* DC loads 

It's OK to only show the controls (on/off & input current limit) if the screen is large enough.

# How to show 7 batteries, 3 tanks and more on one page?

For large systems, the esthetics become less important.

For large systems  like that, its (typically) a power user and/or even professional crew. That will have, besides this app, a custom SCADA type designed system.

And the role of the html5 app is to be a dependable simple mechanism to show all the data. With less focus on looking nice and simple when comparing to a simple boat with one inverter/charger and a BMV; where the html5-app is the only interface.