# Changes between this fork and [the original](https://github.com/DennisMitchell/jellylanguage)

This wiki contains the changes between this fork of Jelly and the original language. The differences can be split into 2 categories:

- Changes to existing atoms/quicks
- New atoms and quicks added

The changes mainly come from the following sources:

- [Open issues](https://github.com/DennisMitchell/jellylanguage/issues) on the Jelly repo
- [Open pull requests](https://github.com/DennisMitchell/jellylanguage/pulls) on the Jelly repo
- [Corpus analysis](https://github.com/DennisMitchell/jellylanguage/issues/91), both Lynn's linked analysis and my own
- Various discussion with Jelly users
- Noticing behaviour where a specific atom leaves an integer argument unchanged, no matter the context, when casting to range or digits would provide more helpful behaviour

Due to these changes, programs in this fork are not always backwards-compatible with Jelly programs

## Changes

The vast majority of changes involve the behaviour of certain atoms when passed integers as arguments when expecting lists.

The following atoms have been changed to automatically cast their left argument to digits if it is an integer:

- `Ȧ`: Any and all; Is non-empty and does not contain a `0`
- `Ạ`: All true
- `E`: All equal
- `Ḣ`: Head; First digit
- `J`: `range(len(x))` in Python
- `L`: Length
- `M`: Indices of maximal elements
- `Ṁ`: Maximum
- `Ṃ`: Minimum
- `T`: Indices of non-zero elements
- `Ṫ`: Tail; Last digit
- `Ṭ`: Untruthy; Return a Boolean array with 1s at the indices in `z`.
- `ċ`: Count;
- `f`: Filter-keep; Remove elements from `x` that aren't in `y`
- `ḟ`: Filter-drop; Remove elements from `x` that are in `y`
- `ḣ`: Head; Return the first `y` digits of `x`
- `i`: Index-of; Return the index of `y` in the digits of `x`
- `j`: Join; Join the digits of `x` with `y`
- `t`: Trim; Remove `y` from the start and end of `x`
- `ṫ`: Tail; Return the last `y` digits of `x`
- `Æṃ`: Mode; Most common digit in `z`
- `ÆḊ`: Norm; Return the norm of the digits of `z`
- `Œg`: Group runs of equal digits

The following atom casts its right argument to digits:

- `ị`: At-index; Return the element of `y` at index `x`

The following atom casts both arguments to digits:

- `y`: Translate; Translate the elements of `y` by the mapping in `x`

The following atoms have been changed in the following ways:

- `Ḍ` casts its left argument to a range
- `‘` and `’` now increment and decrement characters as well
- If both arguments are flat lists (have a depth of 1), `ċ`, `ẹ` and `i` map over their right argument (replacing `ċⱮ`, `ẹⱮ` and `iⱮ` in these cases)
- If both arguments are flat lists (have a depth of 1), `e` maps over its left argument (replacing `e€` in this case)
- `«` has been added as a string terminator. It decompresses the string as `“...»`, then splits on whitespace (Python's `.split()` method)
- `Ɠ` and `ɠ` now return `[]` when the input is empty, and `#`, `¡` and `Ð¡` will use `1`, `0` and `0` respectively if empty input is read

The following quicks have been changed in the following ways:

- `{` and `}` now mimic the behaviour of ``<dyad>`{`` and ``<dyad>`}`` when applied to a dyad
- `"` can now take a nilad `<link><nilad>"` which specifies the depth(s) to vectorise to. Additionally, `<monad>"` is equivalent to `,<monad>¥"`
- `<dyad>'` now flattens the table produced
- When reducing (any of `/`, `\\`, `Ð/`, `Ð\\`, `ƒ`, `Ðƒ`, `ȥ`, `Ðȥ`) by a monad `<monad>`, it is equivalent to reducing by `,<monad>¥`
- `?` will read the last input as the conditional if provided fewer than 3 links
- `` ` `` no longer errors when applied to a monad
- `Þ` and `ÐÞ` can now take a nilad `<link><nilad>Þ`, which will split the left argument into chunks of size `<nilad>`, sort the chunks according to `<link>`, then flatten
- Bug fix to `Ð€` and `Ɱ` that prevented them from running on monads

In addition:

- The typing has been transferred to symbolic integers, similar to [M](https://github.com/DennisMitchell/m), meaning that division now uses exact fractions, as do other math-based atoms (note: this is still in flux, feel free to raise any issues about this)

---

## New features

### Atoms

The following atoms have been added:

#### Nilads

| Symbol | Function |
|:------:|:--------:|
|  `ʂ`   | Returns a list of command-line arguments. Returns `[]` if no arguments are provided |

#### Single-byte dyads

| Symbol | Function |
|:------:|:--------:|
|  `h`   | LCM; Alias for `æl` |
|  `u`   | Unify; Concatenate **y** to each element of **x** |
|  `ḳ`   | Keep; Mask; Keep elements of **y** where the corresponding element of **x** is truthy |
|  `ẓ`   | Zip-filler; Zip **x** with filler **y**, then transpose |
|  `ġ`   | Glue; Concatenate **y** to **x** |
|  `ẏ`   | Translate-flat; Split **x** into adjacent pairs, then for each pair **[a, b]**, replace **a** with **b** in **y**. Works sequentially |

#### `Ø` atoms (assorted nilads)

| Symbol | Function |
|:------:|:--------:|
|  `Øı`  | `[1,ı,-1,-ı]` |
|  `Ø¹`  | `[1,0]` |
|  `Ø²`  | `[2,0]` |
|  `Ø⁹`  | `256` |
|  `Ø⁻`  | `[-1,0,1]` |
|  `Ø,`  | `[0,2]` |
|  `ØI`  | `[[1,0],[0,1]]` |
|  `ØM`  | `[31,28,31,30,31,30,31,31,30,31,30,31]` |
|  `ØT`  | `[hh, mm, ss]` |
|  `ØṬ`  | `[yyyy, mm, dd, hh, mm, ss]` |
|  `ØX`  | `[[0,1],[1,0],[0,-1],[-1,0]]` |
|  `Øḅ`  | `"()[]{}<>"` |
|  `Øm`  | `[[1,1,1],[1,0,1],[1,1,1]]` |
|  `Øṃ`  | `[[1,1,1],[1,1,1],[1,1,1]]` |
|  `Øn`  | `[[0,1,0],[1,0,1],[0,1,0]]` |
|  `Øṇ`  | `[[0,1,0],[1,1,1],[0,1,0]]` |
|  `Øṛ`  | `[0, π/4, π/2, 3π/4]` |
|  `Øṙ`  | `[0, 90, 180, 270]` |
|  `Øx`  | `[[0,1],[1,0]]` |
|  `ØȦ`  | `"BCDEFGHIJKLMNOPQRSTUVWXYZA"` |
|  `Øȧ`  | `"bcdefghijklmnopqrstuvwxyza"` |
|  `ØḊ`  | `"1234567890"` |
|  `ØḢ`  | `"123456789ABCDEF0"` |
|  `Øḣ`  | `"123456789abcdef0"` |

The last 5 are primarily for use with the zero-indexed `ṃ` atom, to avoid `ṙ1¤` being used.

#### `Æ` atoms (arithmetic monads)

| Symbol | Function |
|:------:|:--------:|
|  `Æṇ`  | Euclidean norm |
|  `Æċ`  | **z**'th Catalan number for each **x** in **z** (casts to range by default) |
|  `Æḋ`  | Count prime factors, including multiplicity |
|  `ÆĖ`  | [Inverse of `ÆF`](https://github.com/DennisMitchell/jellylanguage/pull/90) |
|  `Æḟ`  | **z**'th Fibonacci number for each **x** in **z** (casts to range by default) |
|  `Æŀ`  | **z**'th Lucas number for each **x** in **z** (casts to range by default) |
|  `Æṅ`  | **z**'th prime number for each **x** in **z** (casts to range by default) |
|  `ÆṘ`  | Convert **z** from symbolic to floating point

#### `æ` atoms (arithmetic dyads)

| Symbol | Function |
|:------:|:--------:|
|  `æd`  | Euclidean distance between two lists of coordinates |
|  `æĖ`  | Dyadic version of `ÆĖ`, equivalent to `żÆĖ¥` |
|  `æH`  | Bitshift right, no flooring |
|  `æṘ`  | Convert **x** from symbolic to floating point representation with **y** places of precision |

#### `Œ` atoms (other monads)

| Symbol | Function |
|:------:|:--------:|
|  `Œ½`  | Format as a potentially jagged square matrix |
|  `Œ1`  | First element. Does not modify the argument |
|  `Œ0`  | Last element. Does not modify the argument |
|  `Œ¡`  | All partitions of all permutations |
|  `ŒA`  | Index in uppercase alphabet, or 0 |
|  `Œa`  | Index in lowercase alphabet, or 0 |
|  `ŒẠ`  | Index in upper- and lowercase alphabet, or 0 |
|  `Œƈ`  | Unordered triples (`œc3`) |
|  `ŒƇ`  | Unordered triples with replacement (`œċ3`) |
|  `ŒƊ`  | Diagonals. Main diagonal in the middle |
|  `Œɗ`  | Antidiagonals. Main antidiagonal in the middle |
|  `Œe`  | Elements at even indices |
|  `Œġ`  | Group consecutive elements |
|  `ŒI`  | Identity matrix **z × z** 
|  `ŒḲ`  | Split on runs of spaces |
|  `ŒṄ`  | Print as Python `repr`, returns argument |
|  `ŒO`  | Ones; Return the index of each **n** **n** times |
|  `Œo`  | Elements at odd indices |
|  `ŒƤ`  | Index in printable ASCII or 0 |
|  `Œq`  | Keep elements whose elements are unique |
|  `ŒṚ`  | Reverse elements at odd indices |
|  `Œṭ`  | Datetime format. Retrieve `[year, month, day, hour, minute, second]`, selecting based on a bitmask |
|  `ŒU`  | Reverse elements at even indices |
|  `Œv`  | Extract and evaluate digits |
|  `ŒW`  | Extract and group words |
|  `ŒẈ`  | Python's `.split()` method |
|  `ŒỴ`  | Split on runs of newlines |
|  `ŒZ`  | Rotate matrix clockwise |
|  `ŒŻ`  | Rotate matrix counterclockwise |

#### `œ` atoms (other dyads)

| Symbol | Function |
|:------:|:--------:|
|  `œ½`  | Format **x** as a square matrix, padding the final row with **y** |
|  `œ¡`  | All permutations of **x** of lengths 1, 2, 3, ..., **y** |
|  `œC`  | Combinations of **x** without replacement of lengths 1, 2, ..., **y** |
|  `œĊ`  | Combinations of **x** with replacement of lengths 1, 2, ..., **y** |
|  `œj`  | Surround **x** with **y** |
|  `œn`  | Given a matrix **y** and an index **x**, return the von Neuman neighbourhood of the element specified by **x** |
|  `œṇ`  | Given a matrix **y** and an index **x**, return the von Neuman neighbourhood of the element specified by **x**, including **x** |
|  `œṢ`  | Split **x** at runs of **y** |
|  `œẈ`  | Python's `x.split(y)` method |
|  `œẏ`  | Repeatedly apply `ẏ` until a fixed point |

### Quicks

The following quicks have been added:

| Symbol | Description | Syntax | Replaces (if relevant) |
|:------:|:-----------:|:------:|:----------------------:|
|  `Ɓ`   | Bind; Takes a nilad (default: 3) and groups that many links. Returns the result of applying the arguments to each quick | `<links...><nilad>Ɓ` or `<link><link><link>Ɓ` | N/A |
|  `Ƙ`   | Keep-like. Keep elements equal to the right argument under link | `<link>Ƙ` | `<link>⁼¥Ƈ` |
|  `ɱ`   | Quickmap. Map the previous 2 links over the left argument | `<link><link>ɱ` | `<link><link>$€` |
|  `ɲ`   | All neighbours? Maps link over overlapping pairs, then checks if all results are true | `<link>ɲ` | `<link>ƝẠ$` |
|  `ƥ`   | Filter (alias for `Ðḟ`). Discard all items that satisfy a condition | `<condition>ƥ` | `<condition>Ðḟ` |
|  `Ȥ`   | Apply link, transpose, then reapply link | `<link>Ȥ` | `<link>Z$⁺` |
|  `ȥ`   | Reduce by rows or n-wise reduce by rows | `<dyad>ȥ` or `<dyad><nilad>ȥ` | `<dyad>/€` or `<dyad><nilad>/€` |
|  `ÐÞ`  | Sort, descending | `<link>ÐÞ` | `<link>ÞṚ` <br> (saves bytes if `<link>` is dyadic) |
|  `Ð#`  | `nfind` tail | `<condition><amount>Ð#` | `<condition><amount>#Ṫ` <br> (saves bytes if `<condition>` is dyadic) |
|  `Ð/`  | Reduce right or n-wise reduce right | `<dyad>Ð/` or `<dyad><nilad>Ð/` | `U<dyad>@/` or `U<dyad>@<nilad>/` |
|  `Ð\`  | Cumulative reduce right or n-wise overlapping reduce | `<dyad>Ð\` or `<dyad><nilad>Ð\` | `U<dyad>@\` or `U<dyad>@<nilad>\` |
|  `ÐẠ`  | Filter-all. Keep items whose elements all satisfy a condition | `<condition>ÐẠ` | `<condition>Ạ$Ƈ` |
|  `ÐẸ`  | Filter-any. Keep items for which at least one element all satisfies a condition | `<condition>ÐẸ` | `<condition>Ẹ$Ƈ` |
|  `ÐF`  | Like `¡`. Returns the number of intermediate results, not counting the initial result | `<link><repetitions>ÐF` | `<link><repetitions>Ð¡L’` |
|  `Ðƒ`  | Cumulative reduce or n-wise overlapping reduce with right argument as start | `<dyad>Ðƒ` or `<dyad><nilad>Ðƒ` | N/A |
|  `ÐG`  | Group equal adjacent elements then map link over groups | `<link>ÐG` | `Œg<link>€` |
|  `ÐĠ`  | Group by indices then map link over groups | `<link>ÐĠ` | `Ġ<link>€` |
|  `Ðg`  | Apply link, get runs, mold like argument | `<link>Ðg` | `<link>ŒgṁƊ` |
|  `Ðġ`  | Apply link, group by indices, mold like argument | `<link>Ðġ` | `<link>ĠṁƊ` |
|  `Ðɠ`  | Group argument by result of link | `<link>Ðɠ` | `<link>ĠịƊ` |
|  `ÐƘ`  | Keep-unlike. Remove elements equal to the right argument under link | `<link>ÐƘ` | `<link>⁻¥Ƈ` or `<link>⁼¥Ðḟ` |
|  `Ðṁ`  | Map link over argument, then mold like argument | `<link>Ðṁ` | `<link>€ṁ$` |
|  `ÐƬ`  | Count the number of changes until reaching a fixed point | `<link>ÐƬ` | `<link>ƬL’` |
|  `Ð!`  | Map link over permutations of left argument | `<link>Ð!` | `Œ!<link>€` |
|  `ÐP`  | Map link over powerset of left argument | `<link>ÐP` | `ŒP<link>€` |
|  `ÐṖ`  | Map link over partitions of left argument | `<link>ÐṖ` | `ŒṖ<link>€` |
|  `ÐW`  | Like `¿`. Returns the number of intermediate results, not counting the initial result | `<body><condition>ÐW` | `<body><condition>Ð¿L’` |
|  `Ðȥ`  | Cumulative reduce by rows or n-wise overlapping reduce by rows | `<dyad>Ðȥ` or `<dyad><nilad>Ðȥ` | `<dyad>\€` or `<dyad><nilad>\€` |

## Syntax

| Symbol | Description |
|:------:|:-----------:|
|  `(`   | Equivalent to `µƇ`. Filters the argument by the chain to the left. Similarly to `)`, the chain following `(` retains the same left argument as the chain popped by `(`|

---

## Possible additions

- Turn the register into a stack
- Infinite lists
- Over quick (`dmQ -> d(m(x), m(y))`)
- Compressed string that allows for inserting left/right argument