# Built-ins

- [Constants](#constants)
    + [Integer constants](#integer-constants)
    + [Vector constants](#vector-constants)
- [Functions](#functions)
    + [`bool()`](#bool)
    + [`vec1()`, `vec2()`, ..., `vec6()`, and `vec()`](#vec1-vec2--vec6-and-vec)
- [Methods](#methods)
    + [Integer methods](#integer-methods)
        * [`.abs`](#abs)
        * [`.sqrt`](#sqrt)
    + [Cell state methods](#cell-state-methods)
        * [`.id`](#id)
    + [Vector methods](#vector-methods)
        * [`.x`, `.y`, `.z`, `.w`, `.u`, and `.v`](#x-y-z-w-u-and-v)
        * [`.len`](#len)
        * [`.sum`](#sum)
        * [`.product`](#product)

## Constants

### Integer constants

| Name      | Value                                                       |
|:----------|:------------------------------------------------------------|
| `FALSE`   | `0`                                                         |
| `TRUE`    | `1`                                                         |
| `NDIM`    | the number of dimensions                                    |
| `STATES`  | the number of states                                        |
| `MAX_INT` | the largest representable integer (`9223372036854775807`)   |
| `MIN_INT` | the smallest representable integer (`-9223372036854775808`) |

### Vector constants

| Name                | Value           |
|:--------------------|:----------------|
| `C` or `CENTER`     | `[ 0 ]`         |
| `L` or `LEFT`       | `[-1 ]`         |
| `R` or `RIGHT`      | `[ 1 ]`         |
| `N` or `NORTH`      | `[ 0,  1 ]`     |
| `E` or `EAST`       | `[ 1,  0 ]`     |
| `S` or `SOUTH`      | `[ 0, -1 ]`     |
| `W` or `WEST`       | `[-1,  0 ]`     |
| `NE` or `NORTHEAST` | `[ 1,  1 ]`     |
| `SE` or `SOUTHEAST` | `[ 1, -1 ]`     |
| `NW` or `NORTHWEST` | `[-1,  1 ]`     |
| `SW` or `SOUTHWEST` | `[-1, -1 ]`     |
| `U` or `UP`         | `[ 0,  0,  1 ]` |
| `D` or `DOWN`       | `[ 0,  0, -1 ]` |

## Functions

#### `bool()`

_Arguments:_

- `value` ([integer], [cell state], or [vector]) — the value to convert to a boolean

_Returns an [integer]._

`bool()` converts a value to a boolean (represented as an integer that is `0` for "false" or `1` for "true"). See [Conversion to boolean](#conversion-to-boolean) for more details.

#### `vec1()`, `vec2()`, ..., `vec6()`, and `vec()`

_Arguments:_

- `value` (optional [integer] or [vector]; default is `0`) — the value to use for all vector components
- `x`, `y`, `z`, `w`, `u`, and `v` (optional [integer], keyword-only) — the value to use to override an individual vector component

_Returns a [vector]._

`vec1()` through `vec6()` each return a vector of a fixed length. `vec()` returns a vector of length `NDIM`. (E.g. in a 3D automaton, `vec()` is equivalent to `vec3()`.) Each of these functions takes the following arguments:

If `value` is an existing vector, it is truncated or extended with zeros to fit the appropriate length. If `value` is an integer, then a new vector is constructed with `value` for each of its components. If present, the values of `x`, `y`, `z`, `w`, `u`, or `v` override `value` for the given components. Each component is only allowed if it is actually present in the final vector; for example, `z` is not allowed in `vec1()` or `vec2()`, and is only allowed in `vec()` when the automaton has at least three dimensions.

_Examples:_

- Construct a zero vector: `vec()`
    + Returns `[0, 0]` in a 2D automaton, for example
- Construct a vector from a single integer: `vec(1)`
    + Returns `[1, 1]` in a 2D automaton, for example
- Change a single component of a vector: `vec(existing_vec, x = 10)`
    + Returns `[10, existing_vec.y]` in a 2D automaton, for example
- Extend a 2D vector to 3D: `vec3(existing_vec2)`
    + Returns `[existing_vec.x, existing_vec.y, 0]`

## Methods

A method is a function that operates on an existing value. Method calls use the dot operator: `existing_value.method_name(arg1, arg2, arg3)` (with as many arguments as needed). Methods that take zero arguments may omit the parentheses: `existing_value.method_name`. (This mimics attributes/properties in object-oriented languages.)

### Integer methods

#### `.abs`

_No arguments. Returns an [integer]._

`.abs` returns the absolute value of this integer.

#### `.sqrt`

_No arguments. Returns an [integer]._

`.sqrt` returns the integer square root of this integer, rounded down. If this integer is negative, it causes an error.

### Cell state methods

#### `.id`

_No arguments. Returns an [integer]._

`.id` returns the integer ID of this cell state.

### Vector methods

#### `.x`, `.y`, `.z`, `.w`, `.u`, and `.v`

_No arguments. Returns an [integer]._

`.x`, `.y`, `.z`, `.w`, `.u`, and `.v` each return the X, Y, Z, W, U, or V component of the vector, respectively. Vectors which are too short to have that component return `0`. (E.g. `some_vec3.w` returns `0`.)

#### `.len`

_No arguments. Returns an [integer]._

`.len` returns the length of this vector, which is an integer from `1` to `6`. (E.g. `[1, -1, 0].len` returns `3`.)

[integer]: Types#integer
[cell state]: Types#cell-state
[vector]: Types#vector

#### `.sum`

_No arguments. Returns an [integer]._

`.sum` returns the sum of the components of this vector. (E.g. `[1, -5, 12].sum` is `8`.) Combined with elementwise multiplication, this can be used to compute a [dot product](https://en.wikipedia.org/wiki/Dot_product) of two vectors: `(a * b).sum`.

#### `.product`

_No arguments. Returns an [integer]._

`.product` returns the product of the components of this vector. (E.g. `[1, -5, 12].product` is `-60`.)
