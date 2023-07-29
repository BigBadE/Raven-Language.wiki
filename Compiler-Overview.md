The Raven Compiler is a task-based async compiler, which introduces a variety of interesting challenges. To deal with those, the following compiler steps are used:

- Token Generation: Each file is parsed into a list of tokens (one task per file)
- Parsing: Each list of tokens is parsed and the parser returns a list of each top-level element (one task per file)
    - Functions/types aren't linked, so the MethodCall Effect and CreateStruct Effect only pass the name
- Verifying: After parsing, each element is passed to an async verify method, which checks for non-parsing errors
- Constant Folding: Fully compiled functions, after being added to a finished list (to prevent recursion from infinite looping), wait to fold any constants.
- Compiling: Every function is added to a finished list. The compiler runs on a single thread, first waiting for the main function to be passed then compiling it and adding any functions it calls to a separate compiling list. This list is looped, removing and re-adding any functions that aren't ready to be compiled.