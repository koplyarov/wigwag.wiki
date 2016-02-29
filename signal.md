[[Back to reference|Reference]]

```c++
template <
		typename Signature_,
		typename ExceptionHandlingPolicy_ = exception_handling::default_,
		typename ThreadingPolicy_ = threading::default_,
		typename StatePopulatingPolicy_ = state_populating::default_,
		typename LifeAssurancePolicy_ = life_assurance::default_
	>
class signal
{
public:
	template < typename... Args_ >
	signal(Args_&&... args);

	template < typename... Args_ >
	signal(signal_attributes attributes, Args_&&... args);

	signal(const signal&) = delete;
	signal& operator = (const signal&) = delete;

	auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());

	signal_connector<Signature_> connector() const;

	template < typename HandlerFunc_ >
	token connect(const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;

	template < typename HandlerFunc_ >
	token connect(const std::shared_ptr<task_executor>& worker, const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;

	template < typename... Args_ >
	void operator() (Args_&&... args) const;
};

```

# Table of contents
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

# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
signal(Args_&&... args);
```
Forwards the arguments to ...

**Arguments:**
* _args..._ - forwarded to the [[impl_storage|impl_storage]] policy constructor

## variadic arguments constructor with signal_attributes
```c++
template < typename... Args_ >
signal(signal_attributes attributes, Args_&&... args);
```
Sets the signal attributes, and forwards the remaining arguments to ...

**Arguments:**
* _attributes_ - [[signal_attributes]] enum flags
* _args..._ - forwarded to the [[impl_storage|impl_storage]] policy constructor

## copy constructor
```c++
signal(const signal&) = delete;
```
The copy constructor is prohibited

# Methods
## connector
```c++
signal_connector<Signature_> connector() const;
```
Gets the [[signal_connector]] for this signal.

**Return value:** a [[signal_connector]] object.

## connect
```c++
(1)
template < typename HandlerFunc_ >
token connect(const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;

(2)
template < typename HandlerFunc_ >
token connect(const std::shared_ptr<task_executor>& worker, const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;
```

_(1)_ connects a synchronous handler to a signal.  
_(2)_ connects an asynchronous handler to a signal.

**Thread safety:** This is a thread-safe method as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _worker_ - a [[task_executor]] that should be used to invoke the handler
* _handler_ - an function object to be connected to a signal
* _attributes_ - [[handler_attributes]] enum flags

**Return value:** a RAII [[token|token]] object that manages the connection to a signal.

## lock_primitive
```c++
auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());
```
**Return value:** a reference to the lock primitive. The actual type is the same as that of [[threading|threading]] policy's get_primitive() method.

# Operators
<a name="function-call-operator"/>
## operator ()
```c++
template < typename... Args_ >
void operator() (Args_&&... args) const;
```
Invokes the signal.  
Please note that in general case you should lock the signal lock primitive in the code that calls this method. You can get more information [[here]].

**Thread safety:** This MAY OR MAY NOT BE a thread-safe method depending on the [[threading|threading]] policy.

**Arguments:**
* _args..._ - forwarded to the connected handlers

<a name="assignment-operator"/>
## operator =
```c++
signal& operator = (const signal&) = delete;
```
The assignment operator is prohibited