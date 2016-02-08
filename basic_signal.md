[[Back to reference|Reference]]

```c++
template <
		typename Signature_,
		typename ExceptionHandlingPolicy_ = exception_handling::rethrow,
		typename ThreadingPolicy_ = threading::own_recursive_mutex,
		typename StatePopulatingPolicy_ = state_populating::populator_only,
		typename HandlersContainerPolicy_ = handlers_container::list,
		typename HandlersStackContainerPolicy_ = handlers_stack_container::vector,
		typename LifeAssurancePolicy_ = life_assurance::life_tokens,
		typename ImplStoragePolicy_ = impl_storage::shared
	>
class basic_signal;
```