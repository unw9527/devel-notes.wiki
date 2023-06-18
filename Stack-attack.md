## Key idea
1. Find a function call that takes input params from the user (such as scan).
2. Overwrite the stack using your input. Can drop random stuff to fill in the empty stack, but need to replace the return address with a desired address so that the program will jump to where we want to execute.
    * If the starting address of the stack is not randomized, we can simply write some code on the stack and replace the return address with the starting address of our code. Our code will be executed once the original function returns.
    * If randomized, we have to jump to existing code that fulfills our need.