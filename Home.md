Welcome to the Fifth language wiki!

- [[Language Design]]
- [[The Type System]]
- [[Semantics]]
- [[Example Code]]

## Semantics

This folder contains descriptions of the semantics of each operation available as part of the language.

There are three places where it is possible for an operation to hace side-effects:

- In the environment - by creating, setting or modifying the binding for a variable in the scope.
- On the stack - the ongoing dispatching of an operation has the effect of consuming or contributing elements on the stack of the scope
- In the knowledge base - values on the stack, or entities in the environment can be promoted into the knowledge base for the scope.


### Grammatical Components

The elements whose semantics we are documenting, primarily need to come from the language grammar.  But the language runtime makes use of 'meta-functions'.  Meta-functions are ones that, when dispatched, act on the environment itself.  This means that we can use meta-functions to perform actions like declaring variables, creating new scopes, or managing knowledge bases.

I'll start by documenting the metafunctions, which can then form a language used to describe what code gets generated for the top-level grammatical elements.

- Metafunction.Assign (redundant)
- Metafunction.DeclareVariable
- Metafunction.BindVariable
- Metafunction.DereferenceVariable

- fifth
- alias
- block
- explist
- exp.ELT
- exp.EGT
- exp.ELEQ
- exp.EGEQ
- exp.EAnd
- exp.EAdd
- exp.ESub
- exp.EMul
- exp.EDiv
- exp.EArithNegation
- exp.EBool
- exp.EInt
- exp.EDouble
- exp.EString
- exp.WithStmt
- exp.VarDeclStmt
- exp.AssignmentStmt
- exp.EVarname
- exp.EFuncCall
- exp.EParen
- exp.ELogicNegation
- exp.ETypeCreateInst
- exp.IfElseStmt
- formal_parameters
- function_declaration
- function_args
- function_body
- function_call
- function_name
- iri
- qNameIri
- absoluteIri
- iri_query_param
- module_import
- module_name
- packagename
- parameter_declaration
- parameter_type
- parameter_name
- type_initialiser
- type_name
- type_property_init
- var_name
