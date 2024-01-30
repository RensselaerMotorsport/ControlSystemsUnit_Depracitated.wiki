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