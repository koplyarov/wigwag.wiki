[[Back to reference|Reference]]

A [[task_executor]] that processes its task queue in its own thread

Defined in [wigwag/thread_task_executor.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/thread_task_executor.hpp)

```c++
template < typename... Policies_ >
class basic_thread_task_executor : public task_executor
{
public:
	template < typename... Args_ >
	basic_thread_task_executor(Args_&&... args);

	void add_task(std::function<void()> task);
};

using thread_task_executor = basic_thread_task_executor<>;
```

# Table of contents
* [Template arguments](#template-arguments)
  * [Policies_...](#policies_)
* [Constructors](#constructors)
  * [variadic arguments constructor](#variadic-arguments-constructor)
* [Methods](#methods)
  * [add_task](#add_task)

# Template arguments
## Policies_...
The custom [[policies|Reference#template-policies]] list. You can read more in [[this|TutorialAdvanced#template-policies]] tutorial section.

Supported policies:
* [[exception_handling]]

# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
basic_thread_task_executor(Args_&... args);
```
Forwards the arguments to the [[exception_handling]] policy constructor.

**Arguments:**
* _args..._ - forwarded to the [[exception_handling]] policy constructor

# Methods
## add_task
```c++
void add_task(const std::function<void()>& task);
```
Puts a task into a queue.

**Thread safety:** This is a thread-safe method.

**Arguments:**
* _task_ - an std::function that should be executed in the task_executor