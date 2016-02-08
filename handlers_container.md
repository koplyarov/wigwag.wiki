[[Back to reference|Reference]]

```c++
namespace handlers_container
{
	struct list;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [list](#list) (default)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## list
An std::list object is used to hold the handlers.

# How to implement your own policy
```c++
struct my_handlers_container
{
	template < typename HandlerInfo_ >
	class handlers_container
	{
	public:
		using handler_id = /*...*/;

	public:
		const HandlerInfo_& get_handler_info(handler_id id)  { /*...*/ }

		handler_id add_handler(HandlerInfo_ handlerInfo)  { /*...*/ }
		void erase_handler(handler_id id) { /*...*/ }

		const handlers_list& get_container() const { /*...*/ }
	};
};
```
## Nested types
### handlers_container
A storage for the signal handlers.

**Template arguments:**
* *HandlerInfo_* - Some class that is used to store the handler-related data in basic_signal.

## Required type aliases in handlers_container nested class
### handlers_id
```c++
using handler_id = /*...*/;
```
An id of a container element. Should be invalidated only when the corresponding element is removed.

## Required methods in handlers_container nested class
### get_handler_info
```c++
const HandlerInfo_& get_handler_info(handler_id id)  { /*...*/ }
```
Obtains a single element from a container.

**Arguments:**
* _id_ - the id of the requested element

**Return value:** a reference to a const HandlerInfo_ object

### add_handler
```c++
handler_id add_handler(HandlerInfo_ handlerInfo)  { /*...*/ }
```
Adds a new element to a container.

**Arguments:**
* _handlerInfo_ - the element to be added

**Return value:** an id of the element

### erase_handler
```c++
void erase_handler(handler_id id) { /*...*/ }
```
Erases an element from a container.

**Arguments:**
* _id_ - the id of the element to be erased

### get_container
```c++
const handlers_list& get_container() const { /*...*/ }
```
Obtains a reference to a STL-compliant container.

**Return value:** a reference to a const STL-compliant container