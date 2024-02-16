If you want to change the exclude annotations when the optimizer is running (eg because the code doesn't fit without it, or just so you can include an indicator in the app while testing), you can use the `extraExcludes` option.

If you have some code that you only want to include when the optimizer is running, for example, you can put this in monkey.jungle:
```
base.excludeAnnotations = only_with_optimizer
```
Then set the `extraExcludes` option to `without_optimizer;-only_with_optimizer`. Note the `-`, which means "remove this exclude annotation from the build".

Then in your code you can have:

```
(:only_with_optimizer)
function myComplexFunction() {
  // Lots of complexity
}
(:without_optimizer)
function myComplexFunction() { /* empty */ }
```

Alternatively, if you use Garmin's O1 or above, you could write your code this way:
```
(:only_with_optimizer)
const optimizerIsRunning = true

(:without_optimizer)
const optimizerIsRunning = false

function myComplexFunction() {
  if (optimizerIsRunning) {
    // Lots of complexity
  }
}
```
and everything under the if will be removed when the prettier optimizer isn't run.
