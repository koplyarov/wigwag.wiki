[[Back to reference|Reference]]

An abstract base class that represents a task queue.  
[[Here|TutorialIntermediate#async-handlers-and-task_executors]] is the tutorial section.

Defined in [wigwag/task_executor.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/task_executor.hpp)

```c++
struct task_executor
{
	virtual ~task_executor() { }
	virtual void add_task(const std::function<void()>& task) = 0;
};
```

# Table of contents
* [Subclasses](#subclasses)
  * [thread_task_executor](#thread_task_executor)
  * [threadless_task_executor](#threadless_task_executor)
* [Methods](#methods)
  * [add_task](#add_task)

# Subclasses
## thread_task_executor 
[[thread_task_executor]] is a task_executor that processes its task queue in its own thread.

## threadless_task_executor
[[threadless_task_executor]] is a task_executor with a public method that processes its task queue.

# Methods
## add_task
```c++
void add_task(const std::function<void()>& task);
```
Puts a task into a queue.

**Thread safety:** Depends on the interface implementation. See [[thread_task_executor]], [[threadless_task_executor]].

**Arguments:**
* _task_ - an std::function that should be executed in the task_executor