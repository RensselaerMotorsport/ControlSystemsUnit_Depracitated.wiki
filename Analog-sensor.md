Header: [AnalogSensor.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/AnalogSensor.h)

*Inherited By**: 
- [Accelerometer.h]()
- [App.h]()
- [BrakePressure.h]()
- [ShockPot.h]()
- [SteeringColumn.h]()
- [Temperature.h]()
- [WheelFlux.h]()

# Public Functions

- AnalogSensor()
- AnalogSensor(std::string name, DataLogger<T> log, int c, int h, int m)
- [int getChannel()](#int-getchannel)
- [int getMuxChannel()](#int-getmuxchannel)
- [int getChannel()](#int-getchannel)
- [auto getData() -> UDOUBLE override](#auto-getdata---udouble-overide)

# Detailed Description

Abstract class for analog sensors

# Member Function Documentation

## int getChannel()

**Description**: Gets the channel assigned to the sensor.

**Returns**: Returns channel assigned to sensor.

**Example Usage**:
```cpp
int val = anotherFunction(true);
```

## int getMuxChannel()

**Description**: Gets the mux channel assigned to the sensor.

**Returns**: Returns the mux channel assigned to the sensor.

**Example Usage**:
```cpp
int val = another function(true);
```

## auto getData() -> UDOUBLE override

**Description**: Virtual function override that gets and converts the sensor data from the Waveshare adc hat.

**Returns**: Raw data

**Example Usage**:
```cpp
int val = anotherFunction(true);
```