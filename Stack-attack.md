## Key idea
The common name for this kind of attack is *buffer overflow attack*, where we want the original code to execute some code we want.

To overflow the buffer/stack:

1. Find a function call that takes input params from the user (such as scan).
2. Overflow the stack of that function using your input. Can drop random stuff to fill in the empty stack, and replace the return address with where we want to start executing. There are two cases as described below.

## If the data on stack is executable
We can use code-injection attack.

* If the starting address of the stack is not randomized, we can simply write some code on the stack and replace the return address with the starting address of our code (e.g. the top of stack). Our code will be executed once the original function returns.
* If randomized, we cannot know where we shall jump to when returning. We can simply start to overwrite whatever is stored in the return address of the function and continue to write instructions on the caller's stack, since the callee's stack is allocated just above the caller's stack.

## If the data on stack is non-executable  
We have to use Return-Oriented programming (ROP). We can only execute existing code with fixed address. 

* We need to find some *gadget*s, which have some instructions we want and a `ret` at the end. By dumping the entry points of certain gadgets **continuously** on stack, we can execute a chain of gadgets since `ret` in one gadget will jump to the starting point of the next gadget.

In other words, we are **scraping together scattered code snippets** to fulfill our need.


## Side notes
Remember that `ret` does two things: 
1. reads the four-byte value at the top of the stack, and sets the instruction pointer to that value.
2. increases the stack pointer value by four.

Therefore, when executing the chain of gadgets, the stack pointer is incrementing. Specifically, it will always points to the next address on stack when the current gadget is executing.
