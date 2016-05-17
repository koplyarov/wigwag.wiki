[[Back to reference|Reference]]

A policy that defines how the signal internals are created.

```c++
namespace creation
{
	struct ahead_of_time;
	struct lazy;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [ahead_of_time](#ahead_of_time) (default)
  * [lazy](#lazy)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## ahead_of_time
Creates the internals in the signal constructor.

## lazy
Creates the internals on the first connect to a signal, if the signal is created using the default constructor.  
Please note that if the signal is created using a constructor with some parameters, the internals are created right away because there is no way to save the parameters until they are actually needed.

# How to implement your own policy
```c++
struct my_creation
{
	using tag = wigwag::creation::tag<wigwag::api_version<2, 0>>;

	template < typename OwningPtr_, typename DefaultType_ >
	class storage
	{
	public:
		template < typename T_, typename... Args_ >
		void create(Args_&&... args);

		const OwningPtr_& get_ptr() const;
		bool constructed() const;
	};
};
```
## Required nested types
### tag
```c++
using tag = wigwag::creation::tag<wigwag::api_version<2, 0>>;
```
The policy tag. Must be a type alias for *wigwag::creation::tag&lt;wigwag::api_version&lt;2, 0&gt;&gt;*.

### storage
```c++
template < typename OwningPtr_, typename DefaultType_ >
class storage;
```
A class used to store a pointer to signal internals.

**Template arguments:**
* *OwningPtr_* - the pointer type. Has '<i>void reset(DefaultType_&#42;)</i>' and '*explicit operator bool() const*' methods.
* *DefaultType_* - the default type to be created. See [create](#create) method description.

## Required storage nested class methods
### create
```c++
template < typename T_, typename... Args_ >
void create(Args_&&... args);
```
This method should either create a *T_* object passing all the *args...* to its constructor, or prepare everything for doing it later in the [get_ptr](#get_ptr) method.

The *DefaultType_* [storage](#storage) template argument is a hint for *T_*. You may check if these two types are the same, and then use *DefaultType_* in [get_ptr](#get_ptr) method without need to store any runtime type information.

**Template arguments:**
* *T_* - the type of an object to be created
* *Args_...* - the parameter types for *T_* constructor

**Arguments:**
* _args..._ - the arguments that you should forward to *T_* constructor

### get_ptr
```c++
const OwningPtr_& get_ptr() const;
```
This method should return an *OwningPtr_* to a fully created object.

**Return value:** *OwningPtr_* to signal internals

### constructed
```c++
bool constructed() const;
```

**Return value:** a boolean indicating whether the signal internals have been actually created