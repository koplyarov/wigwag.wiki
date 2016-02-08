# signals

- [[basic_signal]]
- [[signal]]

# signal policies

- [[exception_handling]]
	- [[rethrow|exception_handling.rethrow]] (default)
- [[threading]]
	- [[own_recursive_mutex|threading.own_recursive_mutex]] (default)
	- [[own_mutex|threading.own_mutex]]
	- [[none|threading.none]]
- [[state_populating]]
	- [[populator_only|state_populating.populator_only]] (default)
	- [[populator_and_withdrawer|state_populating.populator_and_withdrawer]]
	- [[none|state_populating.none]]
- [[handlers_container]]
	- [[list|handler_container.list]] (default)
- [[life_assurance]]
	- [[life_tokens|life_assurance.life_tokens]] (default)
	- [[none|life_assurance.none]]
- [[impl_storage]]
	- [[shared|life_assurance.shared]] (default)
	- [[inplace|life_assurance.inplace]]

# life control

- [[life_token]]
	- [[life_token::checker|life_token.checker]]
	- [[life_token::execution_guard|life_token.execution_guard]]
- [[token]]