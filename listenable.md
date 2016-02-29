[[Back to reference|Reference]]

```c++
template <
		typename ListenerType_,
		typename ExceptionHandlingPolicy_ = exception_handling::default_,
		typename ThreadingPolicy_ = threading::default_,
		typename StatePopulatingPolicy_ = state_populating::default_,
		typename LifeAssurancePolicy_ = life_assurance::default_
	>
class listenable
{
public:
	using listener_type = ListenerType_;

public:
	template < typename... Args_ >
	listenable(Args_&&... args);

	listenable(const listenable&) = delete;
	listenable& operator = (const listenable&) = delete;

	auto lock_primitive() const -> decltype(_impl->get_lock_primitive().get_primitive());

	token connect(const ListenerType_& listener, handler_attributes attributes = handler_attributes::none) const;

	template < typename InvokeListenerFunc_ >
	void invoke(const InvokeListenerFunc_& invoke_listener_func);
};
```

# Table of contents
* [Constructors](#constructors)
  * [variadic arguments constructor](#variadic-arguments-constructor)
  * [copy constructor](#copy-constructor)
* [Methods](#methods)
  * [connect](#connect)
  * [lock_primitive](#lock_primitive)
  * [invoke](#invoke)
* [Operators](#operators)
  * [operator =](#assignment-operator)

# Constructors
## variadic arguments constructor
```c++
template < typename... Args_ >
listenable(Args_&&... args);
```
Forwards the arguments to ...

**Arguments:**
* _args..._ - forwarded to ...

## copy constructor
```c++
listenable(const listenable&) = delete;
```
The copy constructor is prohibited

# Methods
## connect
```c++
token connect(const ListenerType_& listener, handler_attributes attributes = handler_attributes::none) const;
```
Connects a listener to a listenable.

**Thread safety:** This is a thread-safe method as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _listener_ - an listener_type object to be connected to a listenable
* _attributes_ - [[handler_attributes]] enum flags

**Return value:** a RAII [[token|token]] object that manages the connection to a listenable.

## lock_primitive
```c++
auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());
```
**Return value:** a reference to the lock primitive. The actual type is the same as that of [[threading|threading]] policy's get_primitive() method.

## invoke
```c++
template < typename InvokeListenerFunc_ >
void invoke(const InvokeListenerFunc_& invoke_listener_func);
```
Invokes the listenable.  
Please note that in general case you should lock the listenable lock primitive in the code that calls this method. You can get more information [[here]].

**Thread safety:** This MAY OR MAY NOT BE a thread-safe method depending on the [[threading|threading]] policy.

**Arguments:**
* _invoke_listener_func_ - a function object of a signature _void(const listener_type&)_ that is invoke for each connected listener

# Operators
<a name="assignment-operator"/>
## operator =
```c++
signal& operator = (const signal&) = delete;
```
The assignment operator is prohibited