## Recursion
Recursion is defined as calling a function from itself. Such a function contains a base condition which defines the end of recursion and a transition state, which depends on previous calculations. Each time a recursive function is called, it is added onto the stack and when it returns after hitting the base case, it returns. 

Recursion is memory inefficient, **O(n)** as each function call adds onto the stack.
Iteratively, it can be constant memory but sometime, recursion is easier to implement.

## Dynamic Programming
Dynamic programming amounts to breaking down an optimization problem into simpler sub-problems, and storing the solution (memoization) to each sub-problem so that each sub-problem is only solved once. 

In case of calculation fibinacci sequence, this makes the complexity **O(n)** from **O(2^n(**.