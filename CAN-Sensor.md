Header: [CANSensor.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/CANSensor.h)

*Inherited By*: 
- [BMS]()
- [ECS]()
- [IMD]()

# Public Functions

- CANSensor()
- CANSensor(std::string name, DataLogger<T> log, int hZ, int i)
- [int getID()](#int-getid)
- [U getData() override](#u-getdata-overide)

# Detailed Description

The abstract class above all CAN sensors.

# Member Function Documentation

## int getID()

**Description**: Getter function for the id variable in the class.

**Returns**: The id as an integer.

**Example Usage**:
```cpp
<Not USED YET>
```

###

## U getData() override

**Description**: Function the gets data from CAN module and provides the data to the update function.

**Returns**: Returns template U of data.

**Example Usage**:
```cpp
<Not USED YET>
```

###