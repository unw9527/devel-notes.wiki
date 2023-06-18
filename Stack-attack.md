## Key idea
Also called *buffer overflow attack*, where we want the original code to execute some code we want.

To overflow the buffer/stack:

1. Find a function call that takes input params from the user (such as scan).
2. Overflow the stack of that function using your input. Can drop random stuff/desired code to fill in the empty stack, and replace the return address with where we want to start executing. There are two cases as described below.

## If the data on stack is executable and the stack is not randomized
Code-injection attack: We can simply write some code on the stack and replace the return address with the starting address of our code (e.g. the top of stack). Our code will be executed once the original function returns.

<img src="https://github.com/unw9527/devel-notes/assets/67528514/5b6b9df4-967f-44ac-961a-54e147015885" width=50%>

## If the data on stack is non-executable and the stack is randomized
We can only execute existing code with fixed address. Use Return-Oriented programming (ROP):

* We cannot know where we shall jump to when returning. We can simply start to overwrite whatever is stored in the return address of the function and continue to write code on the caller's stack, since the callee's stack is allocated just above the caller's stack.
* Find some *gadget*s, which each has some instructions we want and a `ret` at the end. By dumping the entry points of certain gadgets **continuously** on stack, we can execute a chain of gadgets since `ret` in one gadget will jump to the starting point of the next gadget.

<img src="https://github.com/unw9527/devel-notes/assets/67528514/cf4439cb-1e71-4383-9f84-d4fbc147e2f1" width=50%>

**Key point**: we are **scraping together scattered code snippets** to fulfill our need.


## Side notes
Remember that `ret` will **pop the address of the next gadget off the stack and jump to it**. Therefore, when executing the chain of gadgets, the stack pointer (`rsp`) is incrementing. Specifically, it will always points to the next address on stack before the current gadget is executed.
