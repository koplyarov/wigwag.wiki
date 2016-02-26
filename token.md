[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
class token
{
public:
	struct implementation;

public:
	template < typename Implementation_, typename... Args_ >
	static token create(Args_&&... args);
};
```

A RAII class for managing generic resource ownership. Used for holding signal connections in wigwag library.  
You can also use it in your code for managing various listeners (e.g. logger sinks) registration/unregistration.

# Table of contents
* [Nested types](#nested-types)
  * [implementation](#implementation)
* [Static methods](#static-methods)
  * [create](#create)

# Nested types
## implementation
```c++
struct implementation
{
	virtual ~implementation() { }
};
```
A base class that implements a resource ownership via its virtual destructor.

# Static methods
## create
```c++
template < typename Implementation_, typename... Args_ >
static token create (Args_&&... args);
```
Creates a token object.  

**Template arguments:**
* *Implementation_* - an [implementation](#implementation) subclass
* *Args_...* - variadic arguments types

**Arguments:**
* _args..._ - forwarded to the Implementation_ class constructor