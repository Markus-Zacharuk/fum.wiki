This document is right now the result of throwing the rules of fun together. A more structured version of this may result later on.

# Influencing Languages
* C and C++: C is the reference defining the semantic of the language. This document describes the meaning of fun features by showing a conversion to C. The reason I don't use C++ for this is, that part of the language reference is it's abi.
* Haskell, ML, lambda calculus and it's typed form: Functions as basis for the semantic of the language.
* lisp, clojure: Calling convention and macro system.
* nim, python: Syntax.

# Strengths
Mathematical stringency combined with the ease of having mutability in one level (that of a function body).

# Limitations
Handling very mutable state machine models. Building an asynchronous server might be hard to implement as of now like other examples. Though it using a database application and talking to it in fun might change things. Even better if that database would be written in fun and offered an interface fitting to fun's style.

# Intensionality versus Extensionality
Yeah let's handle this subject that mathematitians and philosophers, but especially mathematitians like so much.