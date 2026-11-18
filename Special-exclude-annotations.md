There are a couple of exclude annotations that the optimizer treats as "special".

`(:keep)` will prevent the optimizer from removing the `function`, `class` or `module` that it annotates.

`(:inline)` requests that the optimizer inline the annotated function. See [[Inlining]]

`(:force_dce)` typically used with `:inline`, if the compiler fails to remove the function automatically. The function will be removed unless the compiler can prove it's called (rather than the default, where it won't be removed unless the compiler can prove it's not called).