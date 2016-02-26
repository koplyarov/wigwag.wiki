[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
namespace state_populating
{
	struct populator_only;
	struct populator_and_withdrawer;
	struct none;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [populator_only](#populator_only) (default)
  * [populator_and_withdrawer](#populator_and_withdrawer)
  * [none](#none)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## populator_only
A signal holds a [[populator|Populators#populator]] std::function, which is invoked when connecting to a signal.  
This is a default policy because you usually need a [[populator|Populators#populator]] in mutithreaded code and rarely need a [[withdrawer|Populators#withdrawer]]. It is also an acceptable choice for a single-threaded code because the overhead is not that large. 

## populator_and_withdrawer
A signal holds both [[populator|Populators#populator]] and [[withdrawer|Populators#withdrawer]] std::functions, that are invoked when connecting to and disconnecting from a signal.

## none
An empty policy. Best if you don't need state populating (e.g. in single-threaded environment) because it has no overhead.

# How to implement your own policy
```c++
struct my_state_populating
{
	template < typename Signature_ >
	struct handler_processor
	{
		void populate_state(const std::function<Signature_>& handler) const { /*...*/ }
		void withdraw_state(const std::function<Signature_>& handler) const { /*...*/ }
	};
};
```
## Required methods in handler_processor nested class
### populate_state
```c++
void populate_state(const std::function<Signature_>& handler) const;
```
Invoked when a handler is being connected to a signal

**Arguments:**
* _handler_ - the handler

### withdraw_state
```c++
void withdraw_state(const std::function<Signature_>& handler) const;
```
Invoked when a handler is being disconnected from a signal

**Arguments:**
* _handler_ - the handler