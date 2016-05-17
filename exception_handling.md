[[Back to reference|Reference]]

A policy that defines how the exceptions are handled.

```c++
namespace exception_handling
{
	struct none;
	struct print_to_stderr;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [none](#none) (default)
  * [print_to_stderr](#print_to_stderr)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## none
Does not catch anything. This may cause exceptions from one handler to prevent other from being invoked.  
Thus, it is strongly recommended to use a policy that catches and logs the exceptions.  
You may either use the [print_to_stderr](#print_to_stderr) policy or [implement your own](#how-to-implement) based on the log system you use.

The only reason this policy is the default one is that it does not produce any unwanted output.

## print_to_stderr
A very basic logging exception policy. Prints the exception message to the stderr using fprintf.  
Much safer than [none](#none), but cannot be integrated into you log system and catches std::exceptions only.

# How to implement your own policy
```c++
struct my_exception_handling
{
	using tag = wigwag::exception_handling::tag<wigwag::api_version<2, 0>>;

	template < typename Func_, typename... Args_ >
	void handle_exceptions(Func_&& func, Args_&&... args) const;
};
```
## Required nested types
### tag
```c++
using tag = wigwag::exception_handling::tag<wigwag::api_version<2, 0>>;
```
The policy tag. Must be a type alias for *wigwag::exception_handling::tag&lt;wigwag::api_version&lt;2, 0&gt;&gt;*.

## Required methods
### handle_std_exceptions
```c++
template < typename Func_, typename... Args_ >
void handle_exceptions(Func_&& func, Args_&&... args) const;
```
This method should forward _args..._ to the _func_ functor object and handle any exceptions that may be thrown from _func_.

**Arguments:**
* _func_ - the function to be invoked
* _args..._ - the function arguments that you should forward to _func_ functor object