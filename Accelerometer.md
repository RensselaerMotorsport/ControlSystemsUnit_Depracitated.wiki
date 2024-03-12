Header: [Accelerometer.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/AnalogSensors/Accelerometer.h)

# Public Functions

- [Accelerometer()]
- [Accelerometer(int channel, int hZ, int muxChannel)]
- [float get_value()](#float-getvalue)
- [void update()](#void-update)

# Detailed Description

 Accelerometer consists of three separate sensors, thus each will need to be individually constructed. The difference lies in the channel number, and from that, we should be able to tell what axis each corresponds to.

# Member Function Documentation

## float get_value()

**Description**: Getter function for the value variable inside the accelerometer.

**Returns**: The value inside the accelerometer.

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
