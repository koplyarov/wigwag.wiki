[[Back to reference|Reference]]

The attributes of a signal/listenable handler. See [[signal::connect|signal#connect]], [[listenable::connect|listenable#connect]].  
[[Here|TutorialIntermediate#signal-and-handler-attributes]] is the tutorial section.

Defined in [wigwag/handler_attributes.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/handler_attributes.hpp)

```c++
enum class handler_attributes : uint8_t
{
	none = 0x0,
	suppress_populator = 0x1
};

handler_attributes operator | (handler_attributes l, handler_attributes r);
handler_attributes operator & (handler_attributes l, handler_attributes r);
```

# Table of contents
* [Enum values](#enum-values)
  * [none](#none)
  * [suppress_populator](#suppress_populator)
* [Operators](#operators)
  * [operator |](#bitwise-or-operator)
  * [operator &](#bitwise-and-operator)

# Enum values
## none
```c++
none = 0x0
```
No flags are set.

## suppress_populator
```c++
suppress_populator = 0x1
```
Neither populator nor withdrawer are invoked if this flag is set.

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