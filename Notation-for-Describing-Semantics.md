## Stack Effect Notation

    [] => []

    [state prior to dispatching operation] => [State after dispatch]

The individual elements are represented as growing towards the right.  That means the bottom of the stack is on the left of the elements in the stack.

For example, if we had an empty stack, and we performed two pushes like so:

    push(5), push(6)

You would expect `5` as the first pushed element to be at the bottom of the stack at the end:

    [] => [5, 6]

Popping the stack would of course return `6` first and then `5`.

The reason for belaboring this point is to illustrate the fact that the code generation for operations needs to be conscious of the reverse order of emitting elements onto the stack to allow consumption in the order required.  We need to start by thinking of the order of how we want to consume elements from the stack, and work backwards from that to understand what order they need to be pushed onto the stack.



## Environment Effect Notation

    {id -> ?, id2 -> ?} => {id -> value, id2 -> value2}

where `id` is a string with the name of the variable, `?` means whatever value, and `value` typically means whatever concrete value the variable was bound to.

## Knowledge Graph Effect Notation

    () => (<s,p,o>)



