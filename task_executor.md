[[Back to reference|Reference]]

```c++
struct task_executor
{
	virtual ~task_executor() { }
	virtual void add_task(const std::function<void()>& task) = 0;
};
```

# Table of contents
* [Methods](#methods)
  * [add_task](#add_task)

# Methods
## add_task
```c++
void add_task(const std::function<void()>& task);
```
Puts a task into a queue.

**Thread safety:** Depends on the interface implementation. See [[thread_task_executor]], [[threadless_task_executor]].

**Arguments:**
* _task_ - an std::function that should be executed in the task_executor