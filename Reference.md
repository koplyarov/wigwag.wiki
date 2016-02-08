# signals

- basic_signal
- signal

# signal policies

- exception_handling
	- rethrow (default)
- threading
	- own_recursive_mutex (default)
	- own_mutex
	- none
- state_populating
	- populator_only (default)
	- populator_and_withdrawer
	- none
- handlers_container
	- list (default)
- life_assurance
	- life_tokens (default)
	- none
- impl_storage
	- shared (default)
	- inplace

# life control

- life_token
	- life_token::checker
	- life_token::execution_guard
- token