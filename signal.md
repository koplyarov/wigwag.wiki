[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
template <
		typename Signature_,
		typename ExceptionHandlingPolicy_ = exception_handling::rethrow,
		typename ThreadingPolicy_ = threading::own_recursive_mutex,
		typename StatePopulatingPolicy_ = state_populating::populator_only,
		typename HandlersContainerPolicy_ = handlers_container::list,
		typename HandlersStackContainerPolicy_ = handlers_stack_container::vector,
		typename LifeAssurancePolicy_ = life_assurance::life_tokens,
		typename ImplStoragePolicy_ = impl_storage::shared
	>
class signal
{
public:
	signal();

	template < typename... Args_ >
	signal(Args_&&... args);

	signal(const signal&) = delete;
	signal& operator = (const signal&) = delete;

	auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());

	token connect(const handler_type& handler);

	template < typename... Args_ >
	void operator() (Args_&&... args) const;
};

```

# Table of contents
* [Constructors](#constructors)
  * [default constructor](#default-constructor)
  * [variadic arguments constructor](#variadic-arguments-constructor)
  * [copy constructor](#copy-constructor)
* [Methods](#methods)
  * [connect](#connect)
  * [lock_primitive](#lock_primitive)
* [Operators](#operators)
  * [operator ()](#function-call-operator)
  * [operator =](#assignment-operator)

# Constructors
## default constructor
```c++
signal();
```
Uses default constructors to initialize all policies
## variadic arguments constructor
```c++
template < typename... Args_ >
signal(Args_&&... args);
```
Forwards the arguments to the [[impl_storage|impl_storage]] policy constructor. Both available 
[[impl_storage|impl_storage]] implementations use the arguments to initialize ...

**Arguments:**
* _args..._ - forwarded to the [[impl_storage|impl_storage]] policy constructor

## copy constructor
```c++
signal(const signal&) = delete;
```
The copy constructor is prohibited

# Methods
## connect
```c++
token connect(const handler_type& handler);
```
Connects a handler to a signal.

**Thread safety:** This is a thread-safe method as long as the [[threading|threading]] policy assures that.

**Arguments:**
* _handler_ - an std::function object to be connected to a signal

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