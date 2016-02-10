[[Back to home|Home]]

# signals

- [[basic_signal]]
- [[signal]]

# signal policies

- [[exception_handling]]
  - [[rethrow|exception_handling#rethrow]] (default)
  - [[print_to_stderr|exception_handling#print_to_stderr]]
  - [[how to implement your own policy|exception_handling#how-to-implement-your-own-policy]]
- [[threading]]
  - [[own_recursive_mutex|threading#own_recursive_mutex]] (default)
  - [[own_mutex|threading#own_mutex]]
  - [[none|threading#none]]
  - [[how to implement your own policy|threading#how-to-implement-your-own-policy]]
- [[state_populating]]
  - [[populator_only|state_populating#populator_only]] (default)
  - [[populator_and_withdrawer|state_populating#populator_and_withdrawer]]
  - [[none|state_populating#none]]
  - [[how to implement your own policy|state_populating#how-to-implement-your-own-policy]]
- [[handlers_container]]
  - [[list|handlers_container#list]] (default)
  - [[how to implement your own policy|handlers_container#how-to-implement-your-own-policy]]
- [[handlers_stack_container]]
  - [[vector|handlers_stack_container#list]] (default)
  - [[how to implement your own policy|handlers_stack_container#how-to-implement-your-own-policy]]
- [[life_assurance]]
  - [[life_tokens|life_assurance#life_tokens]] (default)
  - [[none|life_assurance#none]]
  - [[how to implement your own policy|life_assurance#how-to-implement-your-own-policy]]
- [[impl_storage]]
  - [[shared|impl_storage#shared]] (default)
  - [[inplace|impl_storage#inplace]]
  - [[how to implement your own policy|impl_storage#how-to-implement-your-own-policy]]

# life control

- [[life_token]]
  - [[life_token::checker|life_token#checker]]
  - [[life_token::execution_guard|life_token#execution_guard]]
- [[token]]
- [[token_pool]]