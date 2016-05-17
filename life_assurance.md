[[Back to reference|Reference]]

A policy that defines how the signal/listenable handlers life control is being performed. This topic is only covered at the [[Rationale]] page, exactly [[here|Rationale#nonblocking-disconnect-method]] and [[here|Rationale#blocking-disconnect-method]].

```c++
namespace life_assurance
{
	struct intrusive_life_tokens;
	struct single_threaded;
	struct none;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [intrusive_life_tokens](#intrusive_life_tokens) (default)
  * [single_threaded](#single_threaded)
  * [none](#none)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## intrusive_life_tokens
This policy uses the same internals as [[life_tokens|life_token]] for signal handler validity control, but is more efficient in terms of memory and CPU usage.  
It is guaranteed that the execution flow is out of the handler after the [[token]] destructor. The [[token]] destructor blocks if the handler is being executed at the moment of disconnecting.

## single_threaded
This policy is good for the case where you access a signal from a single [[task_executor]], but still use async handlers (processed in the same task_executor!).  
It is guaranteed that the async handler will not start executing after the [[token]] destructor. However, the [[token]] destructor does not block if the handler is being executed in another thread at the moment of disconnecting.

## none
A no-overhead policy, good for single-threaded signals.

# How to implement your own policy
```c++
struct my_life_assurance
{
	using tag = wigwag::life_assurance::tag<wigwag::api_version<2, 0>>;

	class shared_data
	{ };

	struct life_assurance
	{
		void release_life_assurance(const shared_data& sd) { /*...*/ }
		bool node_should_be_released() const { /*...*/ }
		bool release_node() const { /*...*/ }
	};

	struct life_checker
	{
		life_checker(const shared_data& sd, const life_assurance& la) { /*...*/ }
	};

	struct execution_guard
	{
		execution_guard(const life_checker& lc) { /*...*/ }
		execution_guard(const shared_data& sd, const life_assurance& la) { /*...*/ }
		bool is_alive() const { /*...*/ }
	};
};
```
## Required nested types
### tag
```c++
using tag = wigwag::life_assurance::tag<wigwag::api_version<2, 0>>;
```
The policy tag. Must be a type alias for *wigwag::life_assurance::tag&lt;wigwag::api_version&lt;2, 0&gt;&gt;*.

### shared_data
```c++
class shared_data
{ /*...*/ };
```
A shared_data object is stored inside a signal, and may hold any objects that are shared between different signal handlers.

### life_assurance
```c++
struct life_assurance
{
	void release_life_assurance(const shared_data& sd) { /*...*/ }
	bool node_should_be_released() const { /*...*/ }
	bool release_node() const { /*...*/ }
};
```
A life_assurance object is stored inside a signal connection token, and is used to control the validity of the handler.

### life_checker
```c++
struct life_checker
{
	life_checker(const shared_data& sd, const life_assurance& la) { /*...*/ }
};
```
A life_checker object is held inside the async handler internals, and references a life_assurance object that will be locked using the execution_guard.

### execution_guard
```c++
struct execution_guard
{
	execution_guard(const life_checker& lc) { /*...*/ }
	execution_guard(const shared_data& sd, const life_assurance& la) { /*...*/ }
	bool is_alive() const { /*...*/ }
};
```
An execution_guard object is created locally for the handler execution time, and is used for checking if the handler is still valid and blocking the signal connection token destructor.

## Required life_assurance nested class constructors
### default constructor
```c++
life_assurance();
```
A default constructor is used to create a new life_assurance object in the [[signal::connect()|signal#connect]] method.

## Required life_assurance nested class methods
### release_life_assurance
```c++
void release_life_assurance();
```
This method is invoked when disconnecting from a signal.  
Any subsequent [execution_guard::is_alive()](#is_alive) calls should return false, and the method should block if there are any associated [execution_guards](#execution_guard) objects until these objects are destroyed.

### node_should_be_released
```c++
bool node_should_be_released() const;
```
This method checks if the signal has the last and only reference to a signal handler node and should release it.

**Return value:** _true_ if a signal should invoke [release_node](#release_node) from the [[signal::operator ()|signal#invokation-operator]], _false_ otherwise

### release_node
```c++
bool release_node() const;
```
This method checks if there are no more references to a signal handler node, and it may be deleted.

**Return value:** _true_ if the a signal handler node should be deleted, _false_ otherwise

## Required life_checker nested class constructors and destructors
### shared_data and life_assurance-parametrized constructor
```c++
life_checker(const shared_data& sd, const life_assurance& la);
```
Constructs a life_checker object.

**Arguments:**
* _sd_ - a reference to a const shared_data object
* _la_ - a reference to a const life_assurance object

## Required execution_guard nested class constructors and destructors
### life_checker-parametrized constructor
```c++
execution_guard(const life_checker& lc);
```
Should lock the [life_assurance](#life_assurance) object, so that its destructor would block if invoked.

**Arguments:**
* _lc_ - a reference to a const life_checker object

### shared_data and life_assurance-parametrized constructor
```c++
execution_guard(const shared_data& sd, const life_assurance& la);
```
Should lock the [life_assurance](#life_assurance) object, so that its destructor would block if invoked.

**Arguments:**
* _sd_ - a reference to a const shared_data object
* _la_ - a reference to a const life_assurance object

### destructor
```c++
~execution_guard();
```
Should unlock the [life_assurance](#life_assurance) object, so that its destructor would return if was blocked.

## Required execution_guard nested class methods
### is_alive
```c++
bool is_alive() const;
```
This method should return false after a [life_assurance::release()](#release) call, true otherwise.

**Return value:** _true_ if it is safe to invoke the signal handler, _false_ otherwise