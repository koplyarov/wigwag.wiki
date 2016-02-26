[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
namespace life_assurance
{
	struct life_tokens;
	struct none;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [life_tokens](#life_tokens) (default)
  * [none](#none)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## life_tokens
This policy uses [[life_tokens|life_token]] for signal handler validity control. It is guaranteed that the execution flow is out of the handler after the [[token]] destructor. The [[token]] destructor blocks if the handler is being executed at the moment of disconnecting.

## none
A no-overhead policy, good for single-threaded signals.

# How to implement your own policy
```c++
struct my_life_assurance
{
	struct life_checker
	{ /*...*/ };

	struct execution_guard
	{
		execution_guard(const life_checker&) { /*...*/ }
		~execution_guard() { /*...*/ }
		bool is_alive() const { /*...*/ }
	};

	struct life_assurance
	{
		life_assurance() { /*...*/ }
		life_assurance(life_assurance&& other) noexcept { /*...*/ }

		life_checker get_life_checker() const { /*...*/ }
		void release() { /*...*/ }
	};
};
```
## Nested types
### life_checker
```c++
struct life_checker
{ /*...*/ };
```
A life_checker object is held inside the handler-related data in signal internals, and references a life_assurance object that will be locked using the execution_guard.

### execution_guard
```c++
struct execution_guard
{
	execution_guard(const life_checker&) { /*...*/ }
	~execution_guard() { /*...*/ }
	bool is_alive() const { /*...*/ }
};
```
An execution_guard object is created locally for the handler execution time, and is used for checking if the handler is still valid and blocking the signal connection token destructor.

### life_assurance
```c++
struct life_assurance
{
	life_assurance() { /*...*/ }
	life_assurance(life_assurance&& other) noexcept { /*...*/ }

	life_checker get_life_checker() const { /*...*/ }
	void release() { /*...*/ }
};
```
A life_assurance object is stored inside a signal connection token, and is used to control the validity of the handler.

## Required execution_guard nested class constructors and destructors
### life_checker-parametrized constructor
```c++
execution_guard(const life_checker&);
```
Should lock the [life_assurance](#life_assurance) object, so that its destructor would block if invoked.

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

**Return value:** a boolean value indicating if it is safe to invoke the signal handler.

## Required life_assurance nested class constructors
### default constructor
```c++
life_assurance();
```
A default constructor is used to create a new life_assurance object in the [[signal::connect()|signal#connect]] method.

### move constructor
```c++
life_assurance(life_assurance&& other) noexcept;
```
life_assurance should have a _noexcept_ move constructor.

## Required life_assurance nested class methods
### get_life_checker
```c++
life_checker get_life_checker() const;
```
Returns a [life_checker](#life_checker) that is held inside the handler-related data, and is used later for handler validity checks.

**Return value:** a [life_checker](#life_checker) object

### release
```c++
void release();
```
This method is invoked when disconnecting from a signal.  
Any subsequent [execution_guard::is_alive()](#is_alive) calls should return false, and the method should block if there are any associated [execution_guards](#execution_guard) objects until these objects are destroyed.