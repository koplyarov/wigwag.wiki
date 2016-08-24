[[Back to reference|Reference]]

A [[task_executor]] with a public method that processes its task queue.

Defined in [wigwag/threadless_task_executor.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/threadless_task_executor.hpp)

```c++
template < typename... Policies_ >
class basic_threadless_task_executor : public task_executor
{
public:
	template < typename... Args_ >
	basic_threadless_task_executor(Args_&&... args);

	void process_tasks();

	void add_task(std::function<void()> task);
};

using threadless_task_executor = basic_threadless_task_executor<>;
```

# Table of contents
* [Template arguments](#template-arguments)
  * [Policies_...](#policies_)
* [Constructors](#constructors)
  * [variadic arguments constructor](#variadic-arguments-constructor)
* [Methods](#methods)
  * [process_tasks](#process_tasks)
  * [add_task](#add_task)

# Template arguments
## Policies_...
The custom [[policies|Reference#template-policies]] list. You can read more in [[this|TutorialAdvanced#template-policies]] tutorial section.

Supported policies:
* [[exception_handling]]
* [[threading]]

# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
basic_threadless_task_executor(Args_&... args);
```
Forwards the arguments to the [[exception_handling]] policy constructor.

**Arguments:**
* _args..._ - forwarded to the [[exception_handling]] policy constructor

# Methods
## process_tasks
```c++
void process_tasks();
```
Synchronously executes all the tasks in the queue.

## add_task
```c++
void add_task(std::function<void()> task);
```
Puts a task into a queue.

**Thread safety:** This is a thread-safe method as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _task_ - an std::function that should be executed in the task_executor