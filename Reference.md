[[Back to home|Home]]

# Signal and listenable
- [[handler_attributes]]
- [[listenable]]
- [[signal]]
- [[signal_attributes]]
- [[signal_connector]]

# Task executors
- [[task_executor]]
- [[thread_task_executor]]
- [[threadless_task_executor]]

# Life control
- [[life_token]]
  - [[life_token::checker|life_token#checker]]
  - [[life_token::execution_guard|life_token#execution_guard]]
- [[token]]
- [[token_pool]]

# Template policies
- [[exception_handling]]
  - [[none|exception_handling#none]] (default)
  - [[print_to_stderr|exception_handling#print_to_stderr]]
  - [[how to implement your own policy|exception_handling#how-to-implement-your-own-policy]]
- [[threading]]
  - [[own_recursive_mutex|threading#own_recursive_mutex]] (default)
  - [[own_mutex|threading#own_mutex]]
  - [[shared_recursive_mutex|threading#shared_recursive_mutex]]
  - [[shared_mutex|threading#shared_mutex]]
  - [[none|threading#none]]
  - [[how to implement your own policy|threading#how-to-implement-your-own-policy]]
- [[state_populating]]
  - [[populator_only|state_populating#populator_only]] (default)
  - [[populator_and_withdrawer|state_populating#populator_and_withdrawer]]
  - [[none|state_populating#none]]
  - [[how to implement your own policy|state_populating#how-to-implement-your-own-policy]]
- [[life_assurance]]
  - [[intrusive_life_tokens|life_assurance#intrusive_life_tokens]] (default)
  - [[single_threaded|life_assurance#single_threaded]]
  - [[none|life_assurance#none]]
  - [[how to implement your own policy|life_assurance#how-to-implement-your-own-policy]]
- [[creation]]
  - [[ahead_of_time|creation#ahead_of_time]] (default)
  - [[lazy|creation#lazy]]
  - [[how to implement your own policy|creation#how-to-implement-your-own-policy]]
- [[ref_counter]]
  - [[atomic|ref_counter#atomic]] (default)
  - [[single_threaded|ref_counter#single_threaded]]
  - [[how to implement your own policy|ref_counter#how-to-implement-your-own-policy]]
