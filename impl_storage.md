[[Back to reference|Reference]]

```c++
namespace impl_storage
{
	struct shared;
	struct inplace;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [shared](#shared) (default)
  * [inplace](#inplace)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## shared
All signal internals are stored in an object that is allocated in heap and managed via std::shared_ptr. A connection token holds a shared pointer to the same object.  
This is a default policy because a library user does not have to think about the relative order of signal and its connection tokens destruction.

## inplace
All signal internals are stored inplace, in a signal member. A connection token holds a C-style pointer to the internals.  
You may want to use it if the design of your application guarantees that any signal object is destroyed strictly after its connection tokens. In this case it will save you some allocations.

# How to implement your own policy
```c++
struct my_impl_storage
{
	template < 
			typename ExceptionHandler_, 
			typename LockPrimitive_, 
			typename HandlerProcessor_, 
			typename HandlersContainer_
		>
	class storage
	{
	public:
		HandlersContainer_& get_handlers_container() { /*...*/ }
		const HandlersContainer_& get_handlers_container() const { /*...*/ }

		const LockPrimitive_& get_lock_primitive() const { /*...*/ }
		const ExceptionHandler_& get_exception_handler() const { /*...*/ }
		const HandlerProcessor_& get_handler_processor() const { /*...*/ }
	};
};
```
## Required nested types
### storage
```c++
template < 
		typename ExceptionHandler_, 
		typename LockPrimitive_, 
		typename HandlerProcessor_, 
		typename HandlersContainer_
	>
class storage;
```
A storage object is used inside the [[signal]] to store all its internals. The internals' types are passed as template arguments.  
You should not usually care about the actual types, all you need to do is store all four objects, and provide some mechanism for their custom initialization.

**Template arguments:**
* *ExceptionHandler_* - an exception handling class
* *LockPrimitive_* - a lock primitive
* *HandlerProcessor_* - a handler processor responsible for populating and withdrawing the state
* *HandlersContainer_* - a container for handlers and related data

## Required storage nested class constructors
Basically, you may use whatever constructors you want. The signal constructor forwards all its arguments to the storage constructor.  
It is a good practice to provide some mechanism for custom initialization of all four template arguments though.

## Required storage nested class methods
### get_handlers_container
```c++
HandlersContainer_& get_handlers_container();
const HandlersContainer_& get_handlers_container() const;
```
A getter for the HandlersContainer_ object. You should provide both const and non-const version.

**Return value:** a reference to a const (or non-const) HandlersContainer_ object

### get_lock_primitive
```c++
const LockPrimitive_& get_lock_primitive() const;
```
A getter for the LockPrimitive_ object.

**Return value:** a reference to a const LockPrimitive_ object

### get_exception_handler
```c++
const ExceptionHandler_& get_exception_handler() const;
```
A getter for the ExceptionHandler_ object.

**Return value:** a reference to a const ExceptionHandler_ object

### get_handler_processor
```c++
const HandlerProcessor_& get_handler_processor() const;
```
A getter for the HandlerProcessor_ object.

**Return value:** a reference to a const HandlerProcessor_ object
