# Active source

[[images/active-source/shore-power.png|width=500px]]
[[images/active-source/generator.png|width=500px]]
[[images/active-source/inverting.png|width=500px]]

## Active source name

Read input configuration from:
```
N/{portalId}/settings/0/Settings/SystemSetup/AcInput1
N/{portalId}/settings/0/Settings/SystemSetup/AcInput2
// 0: not in use; 1: grid, 2: generator, 3: shore
```

Read active source from:
```
N/{portalId}/vebus/{vebusInstanceId}/Ac/ActiveIn/ActiveInput
//  0 = ACin-1, 1 = ACin-2, 240 is none (inverting).
```

Based on which ACin is active, show the "Shore Power" / "Generator" / "Inverting".

[ ] Check - what do we want to show when inverting?

## Voltage

Read the voltage from:
```
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L1/V
```

## Current

Sum the current of the three phases:
```
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L1/I
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L2/I
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L3/I
```

## Power

Sum the power of the three phases:
```
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L1/P
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L2/P
N/{portalId}/vebus/{deviceInstanceId}/Ac/ActiveIn/L3/P
```

# Shore power limit

The user can see the currently selected limit. When clicking the button, a popup appears with values suggested for changing the amperage.

Note: Paths for /CurrentLimit described below are only available starting from version 415 of the VE.Bus device.

## Currently selected limit

[[images/shore-power-limit/shore-power-limit.png|width=500px]]

First, determine which one of the inputs is configured to shore power as described above (ACin-1 or ACin-2).
Then, based on that, read the value of:

```
N/{portalId}/vebus/{vebusInstanceId}/Ac/In/{inputId}/CurrentLimit
```

## List of amperage suggestions

[[images/shore-power-limit/power-limit-suggestions.png|width=500px]]

The list of amperages displayed depends on whether the device is US based or EU based.

To determine that, get the product id from:

```
N/{portalId}/vebus/{vebusInstanceId}/ProductId
```

Then, mask the Product id with `0xFF00`
If the result is `0x1900` or `0x2600` it is an EU model (230VAC)
If the result is `0x2000` or `0x2700` it is an US model (120VAC)

Default values for US/EU are: 

```
USAmperage = [10, 15, 20, 30, 50, 100]
EUAmperage = [6, 10, 13, 16, 25, 32, 63]
```

Each device also has a max value. It can be determined by reading from:

```
N/{portalId}/vebus/{vebusInstanceId}/Ac/In/{inputId}/CurrentLimitGetMax
```

Based on this, only suggestions that fit in the Max limit should be displayed in the popup.

## Limit is not adjustable

[[images/shore-power-limit/shore-limit-not-adjustable.png|width=500px]]

Check if the current limit is adjustable from:

```
N/{portalId}/vebus/{vebusInstanceId}/Ac/In/{inputId}/CurrentLimitIsAdjustable
```
