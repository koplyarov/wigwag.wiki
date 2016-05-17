[[Back to reference|Reference]]

A policy that defines how the [[populators|TutorialIntermediate#the-external-state-and-the-populators]] and [[withdrawers|TutorialAdvanced#passing-resource-ownership-and-the-withdrawers]] work.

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
A signal holds a [[populator|TutorialIntermediate#the-external-state-and-the-populators]] std::function, which is invoked when connecting to a signal.  
This is a default policy because you usually need a [[populator|TutorialIntermediate#the-external-state-and-the-populators]] in mutithreaded code and rarely need a [[withdrawer|TutorialAdvanced#passing-resource-ownership-and-the-withdrawers]]. It is also an acceptable choice for a single-threaded code because the overhead is not that large. 

## populator_and_withdrawer
A signal holds both [[populator|TutorialIntermediate#the-external-state-and-the-populators]] and [[withdrawer|TutorialAdvanced#passing-resource-ownership-and-the-withdrawers]] std::functions, that are invoked when connecting to and disconnecting from a signal.

## none
An empty policy. Best if you don't need state populating (e.g. in single-threaded environment) because it has no overhead.

# How to implement your own policy
```c++
struct my_state_populating
{
	using tag = wigwag::state_populating::tag<wigwag::api_version<2, 0>>;

	template < typename HandlerType_ >
	struct handler_processor
	{
		bool has_populate_state() const { /*...*/ }
		void populate_state(const HandlerType_& handler) const { /*...*/ }

		bool has_withdraw_state() const { /*...*/ }
		void withdraw_state(const HandlerType_& handler) const { /*...*/ }
	};
};
```
## Required nested types
### tag
```c++
using tag = wigwag::state_populating::tag<wigwag::api_version<2, 0>>;
```
The policy tag. Must be a type alias for *wigwag::state_populating::tag&lt;wigwag::api_version&lt;2, 0&gt;&gt;*.

### handler_processor
```c++
template < typename HandlerType_ >
struct handler_processor;
```
A handler_processor object is stored inside a signal.

**Template arguments:**
* *HandlerType_* - the type of a handler (std::function<Signature_> for [[signal]], ListenerType_ for [[listenable]])

## Required methods in handler_processor nested class
### has_populate_state
```c++
bool has_populate_state() const;
```
Used to determine whether the [populate_state](#populate_state) method should be invoked

**Return value:** *false* if the populate_state method invokation may be omitted, *true* otherwise

### populate_state
```c++
void populate_state(const HandlerType_& handler) const;
```
Invoked when a handler is being connected to a signal

**Arguments:**
* _handler_ - the handler

### has_withdraw_state
```c++
bool has_withdraw_state() const;
```
Used to determine whether the [withdraw_state](#withdraw_state) method should be invoked

**Return value:** *false* if the withdraw_state method invokation may be omitted, *true* otherwise

### withdraw_state
```c++
void withdraw_state(const HandlerType_& handler) const;
```
Invoked when a handler is being disconnected from a signal

**Arguments:**
* _handler_ - the handler