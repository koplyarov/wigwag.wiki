[[Back to reference|Reference]]

A helper class for managing multiple [[tokens|token]].  
[[Here|TutorialBasic#token_pool]] is the tutorial section.

Defined in [wigwag/token_pool.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/token_pool.hpp)

```c++
class token_pool
{
public:
	token_pool();
	~token_pool();

	token_pool& operator += (token&& t);
	void add_token(token&& t);
	void release();
};
```

# Table of contents
* [Constructors and destructors](#constructors-and-destructors)
  * [default constructor](#default-constructor)
  * [destructor](#destructor)
* [Methods](#methods)
  * [add_token](#add_token)
  * [release](#release)
* [Operators](#operators)
  * [operator +=](#assignment-by-sum-operator)

# Constructors and destructors
## default constructor
```c++
token_pool();
```
Constructs an empty token pool.

## destructor
```c++
~token_pool();
```
Releases all [[tokens|token]], thus releasing the corresponding resources.

# Methods
## add_token
```c++
void add_token(token&& t);
```
Puts a [[token]] object into the pool.  

**Thread safety:** This is a thread-safe method.

**Arguments:**
* _t_ - the token

## release
```c++
void release();
```
Releases all [[tokens|token]], thus releasing the corresponding resources.

**Thread safety:** This is a thread-safe method.

# Operators
<a name="assignment-by-sum-operator"/>

## operator +=
```c++
token_pool& operator += (token&& t);
```
Puts a [[token]] object into the pool.

**Thread safety:** This is a thread-safe method.

**Arguments:**
* _t_ - the token

**Return value:** a reference to the same token_pool object