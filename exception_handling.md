[[Back to reference|Reference]]

# **Warning:** The documentation is outdated and has to be updated to conform the release wigwag version!

```c++
namespace exception_handling
{
	struct rethrow;
	struct print_to_stderr;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [rethrow](#rethrow) (default)
  * [print_to_stderr](#print_to_stderr)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## rethrow
Rethrows any exception. This may cause exceptions from one handler to prevent other from being invoked.  
Thus, it is strongly recommended to use a policy that logs the exception and does not rethrow it.  
You may either use the [print_to_stderr](#print_to_stderr) policy or [implement your own](#how-to-implement) based on the log system you use.

The only reason this policy is the default one is that it does not produce any unwanted output.

## print_to_stderr
A very basic logging exception policy. Prints the exception message to the stderr using fprintf.  
Much safer than [rethrow](#rethrow), but cannot be integrated into you log system and is only able to obtain the message of std::exception.

# How to implement your own policy
```c++
struct my_exception_handling
{
	void handle_std_exception(const std::exception& ex) const { /*...*/ }
	void handle_unknown_exception() const { /*...*/ }
};
```
## Required methods
### handle_std_exception
```c++
void handle_std_exception(const std::exception& ex) const;
```
This method is invoked when an std::exception is caught.

**Arguments:**
* _ex_ - the exception object

### handle_unknown_exception
```c++
void handle_unknown_exception() const;
```

This method is invoked when an unknown exception is caught.

If there is a certain exceptions hierarchy in your project, you may rethrow the exception and process it right away:

```c++
void handle_unknown_exception() const
{
	try
	{ throw; }
	catch (const CMemoryException* ex)
	{ /*...*/ }
	catch (const CException* ex)
	{ /*...*/ }
}
```