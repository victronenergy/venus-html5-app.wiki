### Systems.

- battery selection should always be on auto; unless specified differently.

**A) Absolut Navetta 68 installation**
- 2 x Skylla-i chargers
- 2 x Phoenix Inverter 24/3000 (230V and 120V for USA)
- 1 x BMV-700

And there are a few more devices, but they won't be connected to Venus:
- 1 x Phoenix charger 24/25 (for engines)
- 1 x BlueSmart 12/30 IP22 (for generators) Which electrical parameters can be monitored with these machines? (device by device) Is it possible to set alarms or change device functions via the interface with Garmin?"

AC Input 1 & 2 settings are (probably) to be configured as not available; we'll find out once we start working on the gui-overview for this.

Expected info in the HTML5 app:
* batteries
* charger
* inverter
* TBD

* AC Inputs will be configured as not available; Does it make sense to configure the "Shore input limit" for Navetta? TBD [waiting for input]. Until further notice, no, do not display.

* Multiple chargers are available:  
** the 2 chargers will likely be in parallel, so they would appear as one big charger instead of two separate ones
** there will also not be any button as well on the "box"; so just showing "Connected" or not

* Multiple inverters are available:
** you should see only one inverter.

**B) Single BMV-700**
Settings:
- Has DC system enabled

html5app: see only battery box & dc loads

**C) Single BMV-702**
BMV configured to measure starter battery voltage.

Settings:
- Has DC-system enabled

html5app: see main battery box & simple battery box with only voltage (the starter battery). And dc loads

**D) Multi + BMV - Off-grid with generator**
Settings:
- AC input type 1 = Generator
- AC input type 2 = Not available
- has DC system disabled

**E) Multi + BMV - Boat without generator**
Settings:
- AC input type 1 = Shore
- AC input type 2 = Not available
- has DC system enabled

**F) Quattro + BMV - boat with generator*
Settings:
- AC input type 1 = Generator
- AC input type 2 = Shore
- has DC system enabled

**G) Charger + BMV - simple boat*
Settings:
- AC input type 1 = shore
- AC input type 2 = not available
- has DC system enabled

**H) Inverter + BMV - typical simple vehicle - only charged from alternator*
Settings:
- AC input types both on not available
- has DC system enabled

**I) Quattro without BMV - Hybrid generator**
Settings:
- AC Input type 1 = generator
- AC input type 2 = grid
- has DC system disabled

