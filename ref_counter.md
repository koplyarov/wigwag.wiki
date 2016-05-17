[[Back to reference|Reference]]

A policy that defines the reference counting mechanism.

```c++
namespace ref_counter
{
	struct atomic;
	struct single_threaded;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [atomic](#atomic) (default)
  * [single_threaded](#single_threaded)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## atomic
A ref_counter that uses std::atomic<int> as a counter value. A good default.

## single_threaded
A ref_counter that uses int as a counter value. This is faster than [atomic](#atomic), but is not thread-safe. You may want to use it in single-threaded signals.

# How to implement your own policy
```c++
struct my_ref_counter
{
	using tag = wigwag::ref_counter::tag<wigwag::api_version<2, 0>>;

	my_ref_counter(int initVal);

	int add_ref() const;
	int release() const;
};
```
## Required nested types
### tag
```c++
using tag = wigwag::ref_counter::tag<wigwag::api_version<2, 0>>;
```
The policy tag. Must be a type alias for *wigwag::ref_counter::tag&lt;wigwag::api_version&lt;2, 0&gt;&gt;*.

## Required constructors
### int-parameterized constructor
```c++
my_ref_counter(int initVal);
```

**Arguments:**
* _initVal_ - initial reference counter value

## Required methods
### add_ref
```c++
int add_ref() const;
```
This method should increase reference counter.

**Return value:** the new reference counter value

### release
```c++
int release() const;
```
This method should decrease reference counter.

**Return value:** the new reference counter value
