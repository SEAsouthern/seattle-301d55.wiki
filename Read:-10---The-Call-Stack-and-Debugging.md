Call Stack: Mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions — what function is currently being run and what functions are called from within that function, etc.
* Uses Last In, First Out (LIFO) principal to temporarily store and manage function invocation (call).

* When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
* Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
* When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
* If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.

(from MDN)

You start with an empty Call Stack and whenever a function is executed it automatically gets added to the Call Stack and after executing all of its codes it is automatically removed. So you start and end with an empty Call Stack.

JavaScript engine is a single-threaded interpreter made up of a heap and a single Call Stack.

Call Stack executes functions one at a time from top to bottom. So synchronous.

Stack Overflow - Occurs when there is a recursive function (a function that calls itself) without an exit point. 
(from freeCodeCamp)
