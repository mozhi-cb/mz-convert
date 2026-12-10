# Changelog

## 1.0.0 - 2026-12-10

### Added
- Initial release: to_bool, to_int_safe, int_to_base, base_to_int,
  bool_to_int, format_fixed, to_float_safe, int_to_binary, binary_to_int,
  num_to_words_small.
- Structured error maps for every invalid-argument path (no native aborts).
- Overflow-safe parsing with explicit 64-bit range errors.
- Manual scaled-integer decimal formatting independent of float display.
- Deterministic test suite and runnable example.
