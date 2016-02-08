[[Back to reference|Reference]]

# basic_signal template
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
class basic_signal;
```

## Constructors
### default constructor
```c++
basic_signal();
```
Uses default constructors to initialize all policies
### constuctor with arguments
```c++
template < typename... Args_ >
basic_signal(Args_&&... args);
```
Forwards the arguments to the [[impl_storage|impl_storage]] policy constructor. Both available [[impl_storage|impl_storage]] implementations use the arguments to initialize ...
### copy constructor
```c++
basic_signal(const basic_signal&) = delete;
```
The copy constructor is prohibited
## Methods
### lock_primitive
```c++
auto lock_primitive() const -> decltype(_storage.get_lock_primitive().get_primitive());
```
**Return value:** a reference to the lock primitive. The actual type is the same as in [[threading|threading]] policy get_lock_primitive() method.
### connect
```c++
token connect(const handler_type& handler);
```
**Arguments:**  
handler - **sdfsdfsf**
**Return value:** a RAII [[token|token]] object that manages the connection to a signal.
## Operators
### operator =
```c++
basic_signal& operator = (const basic_signal&) = delete;
```
The assignment operator is prohibited
### operator ()
```c++
template < typename... Args_ >
void operator() (Args_&&... args) const;
```