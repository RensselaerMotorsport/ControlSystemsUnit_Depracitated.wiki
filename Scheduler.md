# Scheduler

**Purpose**: This folder contains files that make the scheduler work.

# Scheduler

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

**Description**: Registers a sensor with the scheduler, creating a task for it in the priority queue.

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

# Task

Header: [Task.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Scheduler/Task.h)

## Additional Classes

Taskbase.h (Virtual)

## Public Functions

- Task(int id, int hZ, std::shared_ptr<Sensor<T, I>> sensorPtr)
- [void execute(highResTime startTime, highResTime enqueueTime) override](#void-executehighrestime-starttime-highrestime-enqueuetime-override)
- [auto getNextExecTime() const -> highResTime](#auto-getnextexectime-const---highrestime)
- [auto setNextExecTime(highResTime time) -> void](#auto-setnextexectimehighrestime-time---void)
- [void writeDataToFile(std::string filename)](#void-writedatafilestdstring-filename)
- [auto getHZ() const -> int](#auto-gethz-const---int)
- [auto getId() const -> int](#auto-getid-const---int)
- [bool operator<(const TaskBase& rhs) const override](#bool-operatorconst-taskbase-rhs-const-override)

## Detailed Description

The Task class, and its base class TaskBase, manage the execution of tasks related to sensor data retrieval and logging in the control system. Task utilizes a template to accommodate different sensor data types and ensures tasks are executed with consideration to timing and sensor type.

## Member Function Documentation

### void execute(highResTime startTime, highResTime enqueueTime) overrid

**Description**: Executes the task, retrieving and logging sensor data.

**Example Usage**:
```cpp
for (auto& task : taskBuffer) {
    pool.enqueue([task, enqueueTime] {
        auto startTime = std::chrono::system_clock::now();
        task->execute(startTime, enqueueTime);
    });
}
```

### auto getNextExecTime() const -> highResTime

**Description**: Retrieves the next scheduled execution time.

**Returns**: Next scheduled execution time. See: [highResTime]

**Example Usage**:
```cpp
while (!tasks.empty() && currentTime >= tasks.top()->getNextExecTime()) {}
```

### auto setNextExecTime(highResTime time) -> void

**Description**: Sets the next scheduled execution time.

**Example Usage**:
```cpp
task->setNextExecTime(nextTime);
```

### void writeDataToFile(std::string filename)

**Description**: Calls the sensor function under the same name that writes the data to an output file.

**Example Usage**:
```cpp
while(!tasks.empty()) {
    auto task = tasks.top();
    std::string filename = std::to_string(task->getId()) + "_output.csv";
    task->writeDataToFile(filename);
    tasks.pop();
}
```

### auto getHZ() const -> int

**Description**: Retrieves the execution frequency of the task.

**Returns**: The execution frequency in unit of HZ

**Example Usage**:
```cpp
highResTime nextTime = task->getNextExecTime() + std::chrono::milliseconds(1000 / task->getHZ());
```

### auto getId() const -> int

**Description**: Retrieves the identifier of the task.

**Returns**: The id that the task was constructed with.

**Example Usage**:
```cpp
task.getId();
```

### bool operator<(const TaskBase& rhs) const override

**Description**: Compares this task with another based on next execution time.

**Returns**: Logical statement based on the operation

# Thread Pool

Header: [ThreadPool.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Scheduler/ThreadPool.h)

## Public Functions

- ThreadPool(size_t threads)
- ~ThreadPool()
- [void enqueue(std::function<void()> task)](#void-enqueuestdfunctionvoid-task)

## Detailed Description

The ThreadPool class manages a pool of threads that can be utilized to execute tasks in parallel. It maintains a queue of tasks and distributes them among a specified number of worker threads, allowing for concurrent execution of tasks and more efficient use of system resources in a multithreaded environment.

## Member Function Documentation

### void enqueue(std::function<void()> task)

**Description**: Adds a task to the task queue to be executed by a worker thread.

**Example Usage**:
```cpp
for (auto& task : taskBuffer) {
    pool.enqueue([task, enqueueTime] {
        auto startTime = std::chrono::system_clock::now();
        task->execute(startTime, enqueueTime);
    });
}
```

# Sensor ADC

Header: [SensorADC.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Scheduler/SensorADC.h)

## Public Functions

- [void Handler(int signo)](#void-handlerint-signo)
- [void InitADC(void)](#void-initadcvoid)
- [void SetChannelGroup(int channelGroup)](#void-setchannelgroupint-channelgroup)
- [UDOUBLE FetchSensor(int muxChannel, int port)](#udouble-fetchsensorint-muxchannel-int-port)

## Detailed Description

Allows the analog sensors to pull data from the Waveshare ADC.

## Member Function Documentation

### void Handler(int signo)

**Description**: This function serves as a signal handler, primarily for handling system exit signals (like SIGINT which is triggered by Ctrl+C). When invoked, it prints a termination message, performs module deinitialization using DEV_Module_Exit(), and then exits the program.

-- Note to devs: This shouldn't be public, it is used directly by init()

**Example Usage**:
```cpp
signal(SIGINT, Handler);
```

### void InitADC(void)

**Description**: Initializes the Analog-to-Digital Converter (ADC). It sets up signal handling for graceful exits, initializes GPIO settings on the Jetson Nano, and configures the ADC's mode and sampling rate. It also includes exception handling for ADC initialization failures.

**Example Usage**:
```cpp
InitADC();
```

### void SetChannelGroup(int channelGroup)

**Description**: Configures the channel group on the multiplexer. Based on the channelGroup argument, it sets the appropriate GPIO pins to select the desired channel group. This function is essential for directing the multiplexer to the correct group of channels for subsequent operations.

**Example Usage**:
```cpp
NOT USED YET
```

### UDOUBLE FetchSensor(int muxChannel, int port)

**Description**: Retrieves the voltage reading from a specified sensor. It first sets the correct channel group on the multiplexer, then fetches the raw data from the specified ADC channel. The function converts this raw data into a voltage value, taking into account the reference voltage and the data's sign bit.

**Returns**: Voltage value of raw data. See: [UDOUBLE]()

**Example Usage**:
```cpp
NOT USED YET
```