There are a couple of exclude annotations that the optimizer treats as "special".

`(:keep)` will prevent the optimizer from removing the `function`, `class` or `module` that it annotates.

`(:inline)` requests that the optimizer inline the annotated function. See [[Inlining]]