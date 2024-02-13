Header: [Sensor.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Sensors/Sensor.h)

**Inherited By**: 
- [Analog Sensor](https://github.com/RensselaerMotorsport/ControlSystemsUnit/wiki/Analog-Sensor)
- [CAN Sensor](https://github.com/RensselaerMotorsport/ControlSystemsUnit/wiki/CAN-Sensor)
- [Digital Sensor](https://github.com/RensselaerMotorsport/ControlSystemsUnit/wiki/Digital-Sensors)

# Public Functions

- Sensor()
- Sensor(std::string name)
- Sensor(std::string name, DataLogger<T> log, int h)
- [const DataLogger<T>& getDataLog() const](#const-datalogger-getdatalog-const)
- [const std::string getSensorName()](#const-stdstring-getsensorname)
- [const int getHZ()](#int-const-int-gethz)
- [virtual I getData()](#virtual-i-getdata)
- [virtual void update(I var)](#virtual-void-updatei-var)
- [void writeDataToFile(std::string filename)](#void-writedatatofilestdstring-filename)
- [virtual std::string toString(T v)](#virtual-stdstring-tostringt-v)

# Detailed Description

The function of this class is to act as a high-level class for lower-level classes to extend. This class will allow the various sensors to work and communicate with the motor controller class. This class will dictate how sensors behave and fetch/store data received from the physical sensors.

# Member Function Documentation

## const DataLogger<T>& getDataLog() const

**Description**: Getter for the entire data log that the sensor has collected.

**Returns**: Returns data log object.

**Example Usage**:
```cpp
( Unsure if used anywhere )
```

***

## const std::string getSensorName()

**Description**: Getter for the sensor name assigned. Useful for printing.

**Returns**: Reruens sensor name as string.

**Example Usage**:
```cpp
int val = anotherFunction(true);](std::cout << sensor->getSensorName() << " Sensor Data: " << sensorData << std::endl;)
```

***

## int const int getHZ()

**Description**: Getter for HZ of the sensor that was assigned.

**Returns**: Returns hz in int.

**Example Usage**:
```cpp
void Scheduler::registerSensor(int id, Sensor<T, I>& sensor) {
    auto sensorPtr = std::make_shared<Sensor<T, I>>(sensor);
    auto task = std::make_shared<Task<T, I>>(id, sensor.getHZ(), sensorPtr);
    tasks.push(task);
}
```

***

## virtual I getData()

**Description**: Returns the raw data from the sensor. ( Should be done in update, update here after )

**Returns**: Raw data from a sensor in UDOUBLE form.

**Example Usage**:
```cpp
I sensorData = sensor->getData();
```

***

## virtual void update(I var)

**Description**: Updates the sensor's datalog with the current value in the sensor.

**Example Usage**:
```cpp
sensor->update(sensorData);
```

***

## void writeDataToFile(std::string filename)

**Description**: Write the data log data to a file in any format you want.

**Example Usage**:
```cpp
Scheduler::~Scheduler() {
    while(!tasks.empty()) {
        auto task = tasks.top();
        // TODO: Maybe add sensor name when function is made for that.
        std::string filename = std::to_string(task->getId()) + "_output.csv";
        task->writeDataToFile(filename);
        tasks.pop();
    }
}
```

***

## virtual std::string toString(T v)

**Description**: Helper function for writing data to file. ( Protected ) To be implemented by each sensor.

**Returns**: String of raw data from sensor inputed.

**Example Usage**:
```cpp
[int val = anotherFunction(true);](std::string toString(float v) override { return std::to_string(v); })
```