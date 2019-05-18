## The Stack

 > unsupported

_Noodel_ is a stack based language and therein all state is immediately pushed on or popped off of the main stack. _Noodel_ also has another stack that is used for buffering user [input](). But, by default all input from the user is pushed onto the stack and at the end of the script whatever is at the top of the stack is popped off and displayed.

### Arrays

In _Noodel_, the stack is an __Array__ object. This means the stack can be printed like an __Array__ object as well as be swapped out with another __Array__ object. This provides all of the stack functions can be used on an __Array__ object by making it the current stack.