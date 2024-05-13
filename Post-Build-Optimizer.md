The Post Build Optimizer optimizes the generated .prg or .iq file by analyzing and rewriting the byte code. There are a lot of opportunities to optimize the code at this level, which can't be done at the source code level.

This pass is currently considered experimental, and is turned off by default.

### Allow Forbidden Optimizations

Garmin's app store does some basic verification of `.iq` files, and its verifier doesn't like some of the optimizations the post build optimizer does.

To fix this, those optimizations are always disabled when building an `.iq` file.

When building for the simulator, or for a device (for side loading), the "forbidden" optimizations can be enabled by the `allowForbiddenOpts` option. The option is off by default, so that local builds match the final exported build.

Current optimizations include

 - [Control flow optimizations](#control-flow-optimizations)
 - [Dead code elimination](#dead-code-elimination)
 - [Common code sharing](#common-code-sharing)
 - [Remove Argc](#remove-argc)
 - [Variable minimization](#variable-minimization)
 - [Size based PRE](#size-based-pre)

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

Note: Binaries produced with this option enabled now trigger validation errors on the App Store, so it is never enabled for "export" builds. For simulator or device builds it can be enabled, but only if the [allowForbiddenOpts](allow-forbidden-optimizations) option is also enabled. 

Every function begins with an `argc` bytecode which indicates how many arguments the method expects to receive. If the function receives the wrong number, it raises a fatal error, and ends the program.

Since both Garmin's type checker, and `@markw65/prettier-extension-monkeyc` will tell you if you're calling a function with the wrong number of arguments, this bytecode isn't strictly needed at runtime, so it can be dropped, saving two bytes per function.

Since this could change the behavior of a program, it's controlled by an option, and is disabled by default.

### Variable minimization

This is essentially the same optimization as the source-to-source optimizer's [[Minimize Locals|Local-variable-elimination#minimize-locals]], but has more opportunities.

For example, any time you declare a catch variable (ie the `ex` in `try {...} catch (ex) {...}`) Garmin's compiler will allocate a new stack slot for that variable, and there is no way to avoid that at the source level. In the byte code, such variables can be combined, reducing the stack space used by a function.

### Size based PRE

Again, similar to the source to source optimizer's [[Size based PRE|Type-and-Dataflow-analysis#size-based-pre]] pass, but with more opportunities.

For example, in the post build optimizer the names of functions can be pulled out, so that:
```
  foo(a);
  foo(b);
  foo(c);
```
can be effectively re-written as
```
  // Pseudo code only. This can't be done in MonkeyC
  var fooLocal = foo;
  fooLocal(a);
  fooLocal(b);
  fooLocal(c);
```
This saves 3 bytes per call, with a 4 byte initial overhead, so is a win as long as foo is called at least three times.