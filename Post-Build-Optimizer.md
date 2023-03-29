The Post Build Optimizer optimizes the generated .prg or .iq file by analyzing and rewriting the byte code. There are a lot of opportunities to optimize the code at this level, which can't be done at the source code level.

This pass is currently considered experimental, and is turned off by default.

Current optimizations include

 - [Control flow optimizations](#control-flow-optimizations)
 - [Dead code elimination](#dead-code-elimination)
 - [Common code sharing](#common-code-sharing)
 - [Remove Argc](#remove-argc)

### Control flow optimizations

These mainly involve 
- reordering code to avoid branches
- simplifying the code sequences for `&&` and `||`
- removing unreachable code
- removing code that does nothing

### Dead code elimination

This pass finds stores to locals whose value is never used, and removes them, and also any side-effect free code that was used to generate the value stored.

### Common code sharing

This pass finds and removes common code, redirecting one copy to the other.

### Remove Argc

Every function begins with an `argc` bytecode which indicates how many arguments the method expects to receive. If the function receives the wrong number, it raises a fatal error, and ends the program.

Since both Garmin's type checker, and `@markw65/prettier-extension-monkeyc` will tell you if you're calling a function with the wrong number of arguments, this bytecode isn't strictly needed at runtime, so it can be dropped, saving two bytes per function.

Since this could change the behavior of a program, it's controlled by an option, and is disabled by default.