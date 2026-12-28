## Count examined locations

A scanner visits six floor squares but logs eight readings because two squares were checked again. A coverage report should tell the operator how much of the floor remains unexamined. Counting log entries alone loses that information.

**Try it.** Draw ten squares. Mark the first six and revisit two of your marks. How many blank squares remain? What if one revisit detects a close object?

**Check your reasoning.** Four remain blank. New evidence can change a square’s obstacle label without increasing coverage. Keep a separate state for every location.
