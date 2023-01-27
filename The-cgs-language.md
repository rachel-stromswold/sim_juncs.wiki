## introduction
The geometry and source fields used when running simulations are specified in `.geom` files which are written in the cgs (contiguous geometric specification) language. Specific information about geometry is given on the [creating custom junctions](https://github.com/rachel-stromswold/sim_juncs/wiki/Creating-custom-junctions#the-geom-file-format) page. Before that however, it will be useful to provide a primer on the syntax of the cgs language. cgs is a dynamically typed language with support for basic arithmetic and list operations.

## variables
Variables are assigned with C-style syntax. For instance, `foo = 2` will assign the number `2` to the variable named `foo`. Variables are initialized automatically on assignment with inferred type. Currently there are 7 types available:
* `num`s are numbers. All `numeric` types are implemented as floats, and there is currently no dedicated support for integers.
* `string`s are sequences of ascii characters. `string` literals are specified by enclosing quotation marks e.g. `foo = "bar"` will assign the string `"bar"` to the variable `foo`.
* `list`s are sequences of other values. The type of each element in a list need not be identical and lists may be nested. `list`s have dynamic size, and values may be added or removed. For a given `list` `l` and `num` `i`, `l[i]` will access the element at index `i`. If `i` is not an integer, then it will be rounded down to the nearest lower integer. You may also access elements relative to the end of the array by passing a negative index e.g. `l[-1]` will return the last element in the list, `l[-2]` will return the second to last element and so on. Pythonic list interpretations are also supported. For instance `foo = [2*n+1 for n in range(5)]` will give store a list with the positive odd integers less than 10 to the variable `foo`.
* `dict`s are similar to `list`s, but each element in a `dict` may (optionally) have an associated name. For a given `dict `d` and `string` `str`, `d[str]` will access the element with the name matching `str`. `dict` literals are specified by enclosing square brackets. E.g. `foo = ["a",1]` will assign a 2-element list to the variable `foo` and `foo[0]` will give the `string` `"a"` and `foo[1]` will give the `num` `1.0`.
* `vec3`s are 3d-vectors. `vec3` literals are specified by enclosing parentheses preceded by the `vec` keyword. E.g. `foo = vec(1, 0, 0)` will assign the unit vector pointing in the `x` direction to the variable `foo`.
* `mat3x3`s are 3x3 matrices.
* `func`s are user defined functions that accept values and return one value as output.

## arithmetic
