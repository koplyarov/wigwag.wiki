[[Back to reference|Reference]]

```c++
namespace state_populating
{
	struct populator_only;
	struct populator_and_withdrawer;
	struct none;
}

```

# Table of contents
* [Supplied policies](#supplied-policies)
  * [populator_only](#populator_only) (default)
  * [populator_and_withdrawer](#populator_and_withdrawer)
  * [none](#none)
* [How to implement your own policy](#how-to-implement-your-own-policy)

# Supplied policies

## populator_only

## populator_and_withdrawer

## none
An empty policy. Best if you don't need state populating (e.g. in single-threaded environment) because it has no overhead.

# How to implement your own policy
```c++
struct my_state_populating
{
	template < typename Signature_ >
	struct handler_processor
	{
		void populate_state(const std::function<Signature_>& handler) const { /*...*/ }
		void withdraw_state(const std::function<Signature_>& handler) const { /*...*/ }
	};
};
```
## Required methods
### populate_state
### withdraw_state