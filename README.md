# mz_convert

Safe number parsing, base conversion and formatting for Mozhi: signed
integer/float parsing that never aborts, base 2-36 round trips, manual
scaled-integer decimal formatting that never relies on float display, and
small-integer English words. Every public function validates its arguments
first and returns a structured `{ok: false, error: "..."}` map instead of
triggering a native error on bad input.

## Install

```
mz i github:mozhi-cb/mz-convert@v1.0.0
```

## Quick start

```mozhi
import mz_convert

echo(mz_convert.to_int_safe("42").value)                    # 42
echo(mz_convert.to_int_safe("12a").error)                   # to_int_safe: invalid digit "a" ...
echo(mz_convert.to_float_safe("2.5").value)                 # 2.5
echo(mz_convert.to_bool("on").value)                        # true
echo(mz_convert.format_fixed(3.14159, 2).value)             # 3.14
echo(mz_convert.int_to_binary(255).value)                   # 11111111
echo(mz_convert.base_to_int("ff", 16).value)                # 255
echo(mz_convert.num_to_words_small(123).value)              # one hundred twenty-three
```

## API

### to_int_safe(s) → result
Parses an optionally signed (`+`/`-`) decimal integer string; leading and
trailing whitespace is trimmed and leading zeros are accepted. Returns
`{ok: true, value: n}` or an error for empty strings, bare signs, invalid
digits and values that would not fit in a 64-bit int.
Example: `to_int_safe("-7")` → `{ok: true, value: -7}`.

### to_float_safe(s) → result
Parses an optionally signed decimal float string: digits with at most one
`.` and at least one digit total (`.5`, `5.` and `42` are accepted);
whitespace is trimmed. Exponent notation is not supported. The value is
assembled from integer arithmetic, so it is exactly the nearest double of
the written decimal. Errors on empty strings, missing digits, multiple dots
and invalid characters. Example: `to_float_safe("2.5")` → `{ok: true, value: 2.5}`.

### to_bool(v) → result
Accepts the booleans `true`/`false`, the ints `1`/`0`, and the strings
`"yes"`/`"no"`/`"on"`/`"off"` (case-insensitive) and returns
`{ok: true, value: <bool>}`. Any other value is an error naming the
supported inputs. Example: `to_bool("on")` → `{ok: true, value: true}`.

### format_fixed(value, decimals) → result
Manual scaled-integer decimal formatting — never relies on float display.
Rounds the magnitude half-up away from zero at `decimals` fractional digits
(int 0-12) and renders exactly that many digits after the point. `value`
may be an int (handled in exact integer arithmetic) or a float (float
magnitudes whose scaled value exceeds ~2e18 are rejected). A negative
result that rounds to zero loses its sign. Errors on non-number values and
`decimals` outside 0-12. Example: `format_fixed(2.675, 2)` → `{ok: true, value: "2.68"}`.

### int_to_base(n, base) → result
Renders a 64-bit int in `base` 2-36 using digits 0-9 then a-z (lowercase);
negative values get a `-` prefix and zero renders as `"0"`. Errors when `n`
is not an int or `base` is outside 2-36.
Example: `int_to_base(255, 16)` → `{ok: true, value: "ff"}`.

### base_to_int(s, base) → result
Inverse of `int_to_base`: parses an optionally signed digit string in
`base` 2-36 with case-insensitive letters and trimmed whitespace. Errors on
empty strings, digits invalid for the base and 64-bit overflow.
Example: `base_to_int("ff", 16)` → `{ok: true, value: 255}`.

### bool_to_int(b) → result
Maps `true` to 1 and `false` to 0. Errors when `b` is not a boolean.
Example: `bool_to_int(true)` → `{ok: true, value: 1}`.

### int_to_binary(n) → result
Renders a non-negative int in base 2 (see `int_to_base`). Errors when `n`
is not an int or is negative. Example: `int_to_binary(255)` → `{ok: true, value: "11111111"}`.

### binary_to_int(s) → result
Parses a non-negative string of 0/1 digits (trimmed; no sign and no `0b`
prefix). Errors on empty strings, other characters and 64-bit overflow.
Example: `binary_to_int("11111111")` → `{ok: true, value: 255}`.

### num_to_words_small(n) → result
Renders an int 0-999 in English words: lowercase, hyphenated tens-units and
no `and`. Errors when `n` is not an int or is outside 0-999.
Example: `num_to_words_small(123)` → `{ok: true, value: "one hundred twenty-three"}`.

## Testing

```
cd mz_convert && mz test
```

The suite covers every function including invalid-argument error maps and is
fully deterministic (no randomness, network or time dependence).

## License

MIT — Copyright (c) 2026 mozhi-cb. See LICENSE.
