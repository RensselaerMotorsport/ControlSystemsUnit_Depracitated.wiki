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