[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
class token_pool
{
public:
	token_pool& operator += (token&& t);
	void add_token(token&& t);
	void release();
};
```

A helper class for managing multiple [[tokens|token]];

# Table of contents
* [Methods](#methods)
  * [add_token](#add_token)
  * [release](#release)
* [Operators](#operators)
  * [operator +=](#assignment-by-sum-operator)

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