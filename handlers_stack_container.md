[[Back to reference|Reference]]

```c++
namespace handlers_stack_container
{
	struct vector;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [vector](#vector) (default)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## vector
An std::vector object is used to hold the handlers.

# How to implement your own policy
```c++
struct my_handlers_stack_container
{
	template < typename HandlerInfo_ >
	using handlers_stack_container = /*...*/;
};
```
## Nested types
### handlers_stack_container
An STL-compliant container that hold the handlers copies while the signal is being invoked.

**Template arguments:**
* *HandlerInfo_* - Some class that is used to store the handler-related data in basic_signal.