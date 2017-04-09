[[Back to reference|Reference]]

The signal itself.  
Most of the [[tutorial|Tutorial]] is dedicated to the signal class. I recommend reading at least [[basic|TutorialBasic]] and [[intermediate|TutorialIntermediate]] parts before writing any code.

Defined in [wigwag/signal.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/signal.hpp)

```c++
template < typename Signature_, typename... Policies_ >
class signal;

template < typename... ArgTypes_, typename... Policies_ >
class signal<void(ArgTypes_...), Policies_...>
{
public:
	using signature = void(ArgTypes_...);
	using handler_type = std::function<signature>;

	template < typename... Args_ >
	signal(Args_&&... args);

	template < typename... Args_ >
	signal(signal_attributes attributes, Args_&&... args);

	signal(const signal&) = delete;
	signal& operator = (const signal&) = delete;

	auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());

	signal_connector<signature> connector() const;

	template < typename HandlerFunc_ >
	token connect(HandlerFunc_ handler, handler_attributes attributes = handler_attributes::none) const;

	template < typename HandlerFunc_ >
	token connect(std::shared_ptr<task_executor> worker, HandlerFunc_ handler, handler_attributes attributes = handler_attributes::none) const;

	void operator() (ArgTypes_&&... args) const;
};

```

# Table of contents
* [Template arguments](#template-arguments)
  * [Signature_](#signature_)
  * [Policies_...](#policies_)
* [Nested types](#nested-types)
  * [signature](#signature)
  * [handler_type](#handler_type)
* [Constructors](#constructors)
  * [variadic arguments constructor](#variadic-arguments-constructor)
  * [variadic arguments constructor with signal_attributes](#variadic-arguments-constructor-with-signal_attributes)
  * [copy constructor](#copy-constructor)
* [Methods](#methods)
  * [connector](#connector)
  * [connect](#connect)
  * [lock_primitive](#lock_primitive)
* [Operators](#operators)
  * [operator ()](#function-call-operator)
  * [operator =](#assignment-operator)

# Template arguments
## Signature_
The signature of a signal.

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
## signature
```c++
using signature = void(ArgTypes_...);
```
The signature of a signal. The same type as the [Signature_](#signature_) template argument.

## handler_type
```c++
using handler_type = std::function<signature>;
```
The signal handler type. A type alias for std::function&lt;signature&gt;.
# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
signal(Args_&&... args);
```
Forwards the arguments to the policies' internals You can read more in the [[tutorial|TutorialAdvanced#signal-constructors]].

**Arguments:**
* _args..._ - forwarded to the policies' internals

## variadic arguments constructor with signal_attributes
```c++
template < typename... Args_ >
signal(signal_attributes attributes, Args_&&... args);
```
Sets the signal attributes, and forwards the remaining arguments to the policies' internals You can read more in the [[tutorial|TutorialAdvanced#signal-constructors]].

**Arguments:**
* _attributes_ - [[signal_attributes]] enum flags
* _args..._ - forwarded to the policies' internals

## copy constructor
```c++
signal(const signal&) = delete;
```
The copy constructor is prohibited

# Methods
## connector
```c++
signal_connector<signature> connector() const;
```
Gets the [[signal_connector]] for this signal.

**Thread safety:** This is a thread-safe method.

**Return value:** a [[signal_connector]] object.

## connect
```c++
(1)
template < typename HandlerFunc_ >
token connect(HandlerFunc_ handler, handler_attributes attributes = handler_attributes::none) const;

(2)
template < typename HandlerFunc_ >
token connect(std::shared_ptr<task_executor> worker, HandlerFunc_ handler, handler_attributes attributes = handler_attributes::none) const;
```

_(1)_ connects a synchronous handler to a signal.  
_(2)_ connects an asynchronous handler to a signal.

**Thread safety:** This is a thread-safe method for the default signal version. If you use custom policies, it is thread-safe as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _worker_ - a [[task_executor]] that should be used to invoke the handler
* _handler_ - an function object to be connected to a signal
* _attributes_ - [[handler_attributes]] enum flags

**Return value:** a RAII [[token|token]] object that manages the connection to a signal.

## lock_primitive
```c++
auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());
```
**Return value:** a reference to the lock primitive (*std::recursive_mutex* for the default signal version). The actual type is the same as that of [[threading|threading]] policy's [[lock_primitive::get_primitive()|threading#get_primitive]] method.

# Operators
<a name="function-call-operator"/>

## operator ()
```c++
void operator() (ArgTypes_&&... args) const;
```
Invokes the signal.  
Please note that in general case you should lock the signal's [lock primitive](#lock_primitive) in the code that calls this method. You can get more information [[here|TutorialIntermediate#guarding-an-external-state-with-a-signal-mutex]].

**Thread safety:** This is a thread-safe method for the default signal version. If you use custom policies, it MAY OR MAY NOT BE a thread-safe method even with a thread-safe [[threading|threading]] policy (e.g. with all policies that use a non-recursive mutex)!

**Arguments:**
* _args..._ - forwarded to the connected handlers

<a name="assignment-operator"/>

## operator =
```c++
signal& operator = (const signal&) = delete;
```
The assignment operator is prohibited