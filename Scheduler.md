Header: [Scheduler.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Scheduler/Scheduler.h)

## Public Functions

- Scheduler()
- ~Scheduler()
- [void registerSensor(int id, Sensor<T, I>& sensor)](#void-registersensorint-id-sensort-i-sensor)
- [void run()](#void-run)
- [void stop()](#void-stop)

## Detailed Description

The Scheduler class is responsible for managing and executing tasks in a timely manner. It utilizes a priority queue to manage tasks and ensures they are executed at the appropriate times, facilitating the coordination and management of sensor data and tasks in the control system.

## Member Function Documentation

### void registerSensor(int id, Sensor<T, I>& sensor)

**Description**: Registers a sensor with the scheduler, creating a task for it in the priority queue. This function sacrifices safety for ease of use; if you delete the sensor from outside the contained scheduler you will break it.

**Example Usage**:
```cpp
scheduler.registerSensor(id++, accelerometer);
```

### void run()

**Description**: Begins the scheduler's execution, managing and executing tasks.

**Example Usage**:
```cpp
scheduler.run();
```

### void stop()

**Description**: Stops the scheduler from running.

**Example Usage**:
```cpp
scheduler.stop();
```