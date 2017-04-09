[[Back to reference|Reference]]

The attributes of a signal. See the appropriate [[signal constructor|signal#variadic-arguments-constructor-with-signal_attributes]].  
[[Here|TutorialIntermediate#signal-and-handler-attributes]] is the tutorial section.

Defined in [wigwag/signal_attributes.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/signal_attributes.hpp)

```c++
enum class signal_attributes
{
	none = 0x0,
	connect_sync_only = 0x1,
	connect_async_only = 0x2
};

signal_attributes operator | (signal_attributes l, signal_attributes r);
signal_attributes operator & (signal_attributes l, signal_attributes r);
```

# Table of contents
* [Enum values](#enum-values)
  * [none](#none)
  * [connect_sync_only](#connect_sync_only)
  * [connect_async_only](#connect_async_only)
* [Operators](#operators)
  * [operator |](#bitwise-or-operator)
  * [operator &](#bitwise-and-operator)

# Enum values
## none
```c++
none = 0x0
```
No flags are set.

## connect_sync_only
```c++
connect_sync_only = 0x1
```
Only synchronous handlers are allowed if this flag is set. The [[signal::connect|signal#connect]] method throws an exception if an asynchronous handler is being connected.

## connect_async_only
```c++
connect_async_only = 0x2
```
Only asynchronous handlers are allowed if this flag is set. The [[signal::connect|signal#connect]] method throws an exception if a synchronous handler is being connected.

# Operators
<a name="bitwise-or-operator"/>

## operator |
```c++
handler_attributes operator | (handler_attributes l, handler_attributes r);
```
'Bitwise or' operator. As usual, used for setting flags.

**Arguments:**
* _l_ - left operand
* _r_ - right operand

<a name="bitwise-and-operator"/>

## operator &
```c++
handler_attributes operator & (handler_attributes l, handler_attributes r);
```
'Bitwise and' operator. As usual, used for resetting flags or checking if a flag is set.

**Arguments:**
* _l_ - left operand
* _r_ - right operand