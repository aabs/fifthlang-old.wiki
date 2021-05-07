Welcome to the Fifth language wiki!

- [[Example Code]]
- [[Language Design]]
- [[The Type System]]
- [[Semantics]]

## Semantics

This folder contains descriptions of the semantics of each operation available as part of the language.

There are three places where it is possible for an operation to hace side-effects:

- In the environment - by creating, setting or modifying the binding for a variable in the scope.
- On the stack - the ongoing dispatching of an operation has the effect of consuming or contributing elements on the stack of the scope
- In the knowledge base - values on the stack, or entities in the environment can be promoted into the knowledge base for the scope.
