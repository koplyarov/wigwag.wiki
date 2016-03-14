[[Back to reference|Reference]]

A RAII class for managing generic resource ownership. Used for holding signal/listenable connections in wigwag library. You can also use it in your code for managing various listeners (e.g. [[logger sinks|TutorialIntermediate#more-explicit-passing-of-the-ownership]]) registration/unregistration.  
[[Here|TutorialBasic#hello-world]] is the tutorial section. :)

Defined in [wigwag/token.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/token.hpp)

```c++
class token
{
public:
	struct implementation
	{
		virtual void release_token_impl() = 0;
		virtual ~implementation() { }
	};

public:
	token(token&& other);
	~token();

	token& operator = (token&& other);

	token(const token&) = delete;
	token& operator = (const token&) = delete;

	template < typename Implementation_, typename... Args_ >
	static token create(Args_&&... args);

	void reset();
};
```

# Table of contents
* [Nested types](#nested-types)
  * [implementation](#implementation)
* [Constructors and destructors](#constructors-and-destructors)
  * [move constructor](#move-constructor)
  * [copy constructor](#copy-constructor)
  * [destructor](#destructor)
* [Static methods](#static-methods)
  * [create](#create)
* [Methods](#methods)
  * [reset](#reset)
* [Operators](#operators)
  * [operator =](#assignment-operator)

# Nested types
## implementation
```c++
struct implementation
{
	virtual void release_token_impl() = 0;
	virtual ~implementation() { }
};
```
A base class that manages a resource ownership via release_token_impl method.

# Constructors and destructors
## move constructor
```c++
token(token&& other);
```
Just an ordinary move constructor. Nothing special.

## copy constructor
```c++
token(const token&) = delete;
```
The copy constructor is prohibited.

## destructor
```c++
~token();
```
Resets a token object if it hasn't been reset before.  
Releases the associated resource (e.g. signal connection).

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

# Methods
## reset
```c++
void reset();
```
Resets a token object if it hasn't been reset before.  
Releases the associated resource (e.g. signal connection).

**Thread safety:** This is NOT a thread-safe method. If you assign to a token from one thread, and reset it from another, you should guard the token with a mutex or something else.

# Operators
<a name="assignment-operator"/>
## operator =
```c++
(1)
token& operator = (const token&) = delete;

(2)
token& operator = (token&&);
```
_(1)_  
The copy assignment operator is prohibited

_(2)_  
The move assignment operator resets the token object, and then moves the resource ownership from another one

**Thread safety:** (2) is NOT a thread-safe method. If you assign to a token from different threads, you should guard the token with a mutex or something else.