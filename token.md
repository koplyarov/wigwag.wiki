[[Back to reference|Reference]]

A RAII class for managing generic resource ownership. Used for holding signal/listenable connections in wigwag library.  
[[Here|TutorialBasic#hello-world]] is the tutorial section.

Defined in [wigwag/token.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/token.hpp)

```c++
class token
{
public:
	token(token&& other);
	~token();

	token& operator = (token&& other);

	token(const token&) = delete;
	token& operator = (const token&) = delete;

	void reset();
};
```

# Table of contents
* [Constructors and destructors](#constructors-and-destructors)
  * [move constructor](#move-constructor)
  * [copy constructor](#copy-constructor)
  * [destructor](#destructor)
* [Methods](#methods)
  * [reset](#reset)
* [Operators](#operators)
  * [operator =](#assignment-operator)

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
The move assignment operator [resets](#reset) the token object, and then moves the resource ownership from another one

**Thread safety:** (2) is NOT a thread-safe method. If you assign to a token from different threads, you should guard the token with a mutex or something else.