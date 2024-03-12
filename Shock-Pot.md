Header: [ShockPot.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/AnalogSensors/ShockPot.h)

# Public Functions

- [ShockPot(int channel, int hZ, int muxChannel)]
- [float get_distance()](#float-getdistance)
- [float get_acceleration()](#float-getacceleration)
- [void update()](#void-update)

# Detailed Description

Measures the position of the shock on a given wheel Acceleration can be estimated by using the previous 3 position values (function in AccelCalc.cpp)

# Member Function Documentation

## float get_distance()

**Description**: Getter function for the distance variable inside the ShockPot.

**Returns**: The pressure value inside the ShockPot.

**Example Usage**:
```cpp
<Not USED YET>
```

## float get_acceleration()

**Description**: Calculates the acceleration of the Shockpot.

**Returns**: The acceleration in meters per second squared.

**Example Usage**:
```cpp
<Not USED YET>
```

## void update()

**Description**: Updates the information in the sensor datalog.

**Example Usage**:
```cpp
<Not USED YET>
```

