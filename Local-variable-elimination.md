In MonkeyC, all the locals declared in a function are allocated unique stack slots, even if they're declared in different scopes. This can result in more stack space being used than necessary. In addition, code which declares multiple variables, but only uses one at a time, can be simplified to use a single variable, again saving stack space, and possibly code space.

To mitigate these problems, this optimizer provides two options (enabled by default).

* [minimizeLocals](#minimize-locals)
* [singleUseCopyProp](#single-use-copy-propagation)

### Minimize Locals

This optimization attempts to find local variables whose lifetimes do not conflict, and merge them into a single variable. This can result in less code, and less stack space.

```
function foo(x, y) {
  var a = x + y;
  var b = a * 2;
  return b + 3;
}
```
becomes
```
function foo(x, y) {
  x = x + y;
  x = x * 2;
  return x + 3;
}
```

### Single Use Copy Propagation

Often variables are introduced to make the code more readable, or to give meaningful names to parts of an expression. If the variable is only used once, and its used before the value being assigned has changed, the assignment can be removed, and the use of the variable can be replaced by the expression that was assigned to it.

```
function bar(x, y) {
  var a = x + y;
  baz(a);
}
```
becomes
```
function bar(x, y) {
  baz(x + y);
}
```
Saving 4 bytes of code size, and saving one stack slot.

Similarly, the example from the [Minimize Locals](#minimize-locals) section becomes

```
function foo(x, y) {
  return (x + y) * 2 + 3;
}
```
