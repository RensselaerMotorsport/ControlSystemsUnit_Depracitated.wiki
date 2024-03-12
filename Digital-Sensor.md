Header: [DigitalSensor.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/DigitalSensor.h)

*Inherited By*: 
- [GPS]()

# Public Functions

- [DigitalSensor()]
- [DigitalSensor(std::string name, DataLogger<T> log, int hz, int p)]
- [U getData() override](#u-getdata-overide)

# Detailed Description

Abstract class for digital sensors.

# Member Function Documentation

## U getData() override

**Description**: Virtual function override that gets and converts the sensor data from the Waveshare adc hat.

**Returns**: Raw data from the sensor. Often transformed into usable data by transfer functions.

**Example Usage**:
```cpp
void execute(highResTime startTime, highResTime enqueueTime) override {
    // Read data from sensor and update the sensor's data log
    I sensorData = sensor->getData();
    sensor->update(sensorData);
}
```
