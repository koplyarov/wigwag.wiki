[[Back to reference|Reference]]

A class that hides the signal implementation details. Very useful for public interfaces.  
[[Here|TutorialAdvanced#signal-connectors]] is the tutorial section.

Defined in [wigwag/signal_connector.hpp](https://github.com/koplyarov/wigwag/blob/master/include/wigwag/signal_connector.hpp)

```c++
template < typename Signature_ >
class signal_connector
{
public:
	template < typename HandlerFunc_ >
	token connect(const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;

	template < typename HandlerFunc_ >
	token connect(const std::shared_ptr<task_executor>& worker, const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;
};
```

# Table of contents
* [Methods](#methods)
  * [connect](#connect)

# Methods
## connect
```c++
(1)
template < typename HandlerFunc_ >
token connect(const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;

(2)
template < typename HandlerFunc_ >
token connect(const std::shared_ptr<task_executor>& worker, const HandlerFunc_& handler, handler_attributes attributes = handler_attributes::none) const;
```

_(1)_ connects a synchronous handler to a signal.  
_(2)_ connects an asynchronous handler to a signal.

**Thread safety:** This is a thread-safe method as long as the [[threading|threading]] policy of the corresponding signal assures that.

**Arguments:**
* _worker_ - a [[task_executor]] that should be used to invoke the handler
* _handler_ - an function object to be connected to a signal
* _attributes_ - [[handler_attributes]] enum flags

**Return value:** a RAII [[token|token]] object that manages the connection to a signal.