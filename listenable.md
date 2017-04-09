[[Back to reference|Reference]]

An alternative notification mechanism. The important difference between [[signal]] and listenable is that listenable does not support the asynchronous handlers. As for the rest, which one to use depends on your personal preferences.  
[[Here|TutorialIntermediate#listenable-and-listeners]] is the tutorial section.

Defined in [wigwag/listenable.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/listenable.hpp)

```c++
template < typename ListenerType_, typename... Policies_ >
class listenable
{
public:
	using listener_type = ListenerType_;

	template < typename... Args_ >
	listenable(Args_&&... args);

	listenable(const listenable&) = delete;
	listenable& operator = (const listenable&) = delete;

	auto lock_primitive() const -> decltype(_impl->get_lock_primitive().get_primitive());

	token connect(ListenerType_ listener, handler_attributes attributes = handler_attributes::none) const;

	template < typename InvokeListenerFunc_ >
	void invoke(const InvokeListenerFunc_& invoke_listener_func);
};
```

# Table of contents
* [Template arguments](#template-arguments)
  * [ListenerType_](#listenertype_)
  * [Policies_...](#policies_)
* [Nested types](#nested-types)
  * [listener_type](#listener_type)
* [Constructors](#constructors)
  * [variadic arguments constructor](#variadic-arguments-constructor)
  * [copy constructor](#copy-constructor)
* [Methods](#methods)
  * [connect](#connect)
  * [lock_primitive](#lock_primitive)
  * [invoke](#invoke)
* [Operators](#operators)
  * [operator =](#assignment-operator)

# Template arguments
## ListenerType_
The listener type. :)

## Policies_...
The custom [[policies|Reference#template-policies]] list. You can read more in [[this|TutorialAdvanced#template-policies]] tutorial section.

Supported policies:
* [[exception_handling]]
* [[threading]]
* [[state_populating]]
* [[life_assurance]]
* [[creation]]
* [[ref_counter]]

# Nested types
## listener_type
```c++
using listener_type = ListenerType_;
```
The listener type. The same type as the [ListenerType_](#listenertype_) template argument.

# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
listenable(Args_&&... args);
```
Forwards the arguments to the policies' internals You can read more in the [[tutorial|TutorialAdvanced#signal-constructors]].

**Arguments:**
* _args..._ - forwarded to the policies' internals

## copy constructor
```c++
listenable(const listenable&) = delete;
```
The copy constructor is prohibited

# Methods
## connect
```c++
token connect(ListenerType_ listener, handler_attributes attributes = handler_attributes::none) const;
```
Connects a listener to a listenable.

**Thread safety:** This is a thread-safe method for the default listenable version. If you use custom policies, it is thread-safe as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _listener_ - a listener_type object to be connected to a listenable
* _attributes_ - [[handler_attributes]] enum flags

**Return value:** a RAII [[token|token]] object that manages the connection to a listenable.

## lock_primitive
```c++
auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());
```
**Return value:** a reference to the lock primitive (*std::recursive_mutex* for the default listenable version). The actual type is the same as that of [[threading|threading]] policy's [[lock_primitive::get_primitive()|threading#get_primitive]] method.

## invoke
```c++
template < typename InvokeListenerFunc_ >
void invoke(const InvokeListenerFunc_& invoke_listener_func);
```
Invokes the listenable.  
Please note that in general case you should lock the listenable's [lock primitive](#lock_primitive) in the code that calls this method. You can get more information [[here|TutorialIntermediate#guarding-an-external-state-with-a-signal-mutex]].

**Thread safety:** This is a thread-safe method for the default listenable version. If you use custom policies, it MAY OR MAY NOT BE a thread-safe method even with a thread-safe [[threading|threading]] policy (e.g. with all policies that use a non-recursive mutex)!

**Arguments:**
* _invoke_listener_func_ - a function object of a signature _void(const listener_type&)_ that is invoked for each connected listener

# Operators
<a name="assignment-operator"/>

## operator =
```c++
signal& operator = (const signal&) = delete;
```
The assignment operator is prohibited