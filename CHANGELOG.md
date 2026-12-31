# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.5.1] - 2026-12-31

### Changed

- Parsing and decoding a long string look for its end and its escapes a word at a time, and decoding copies what is between escapes whole (#45, in part).

## [0.5.0] - 2026-12-22

### Changed

- **Breaking:** `MAX_LEN` is a `u64`, where it was a `usize`. The value does not fit a 32-bit `usize`, so the module did not build for a 32-bit target.
- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.4.0] - 2026-12-14

### Changed

- **Breaking:** a document's containers live in a pool the document owns, drawn from its allocator in chunks and handed out by an inline bump with no `Allocator` call. The first chunk is sized from the input. A `Value` is sixteen bytes, its kind, flag and length packed in one tag, and an object member is a key value beside its value. `Span`, `Items` and `Members` are removed, `Value` and `Member` change shape, and a string or container holds at most `MAX_LEN` (2^48 - 1) bytes or entries. No function signature changes.
- The parser reads arrays and objects in loops of their own and scalars in place, recursing only into nested containers. Builders store an append that fits and move growth out of line. The writer holds its cursor in a local, emits scalars in place and writes floats straight into its buffer through std's `format.put_f64`. std 10.17 or newer is required.
- Against C/Gcc on LangArena, Json::ParseDom and ParseMapping go from about 2.5x to 1.96x in cycles, and Generate from 2.4x to 1.81x (#45, in part).

## [0.3.0] - 2026-12-14

### Changed

- **Breaking:** a document owns its tree in one arena drawn from the caller's allocator, and a value belongs to its document. `parse` returns a `value.Document`, made by `document_init` and read through `document_root`. `dnit` takes the document and frees the whole tree in one release, with no per-node walk. `array_append`, `object_append`, `object_set` and `reserve` take the document a container belongs to, in place of an allocator. `object_set` no longer frees the value it replaces: its memory stays until the document is freed. A value can't outlive its document or be freed alone. On LangArena, Json::ParseDom and ParseMapping take 18% fewer instructions, and Generate 15% fewer (#45, in part).

## [0.2.2] - 2026-12-13

### Changed

- std 10.13 or newer is required. The number parser gathers the digits and their power of ten in its one pass over the number and hands them to std's `scale.parse`. Only numbers longer than nineteen digits are read a second time. Parsed floats are checked bit for bit against `parse_f64_len`.
- The parser and writer inline their common paths: whitespace skipping, the member stack, punctuation and keys. Keys and strings are copied straight into the output buffer and checked against a per-byte escape table. LangArena's Json::ParseDom runs 40% faster (0.634 s to 0.381 s), ParseMapping 41% (1.582 s to 0.941 s), and Generate 14% (1.712 s to 1.480 s), before std 10.14.2's float speedups (#45, in part).

## [0.2.1] - 2026-12-12

### Changed

- `Value` holds one payload selected by its kind, 32 bytes instead of 80, and an object keeps each key with its value in one block, so it costs one allocation instead of three. The accessors and builders keep their signatures and their results on a value of another kind. On the LangArena JSON benchmarks, user-mode instructions drop by 18% for Generate (30.78G to 25.29G), 15% for ParseDom (12.43G to 10.52G) and 15% for ParseMapping (31.02G to 26.23G), and cycles by 36%, 14% and 16% (#41).

## [0.2.0] - 2026-12-12

### Added

- Arrays and objects are built through `array_append`, `object_append`, `object_set` and `reserve`, which own the storage's growth and layout, and the `make_*`, `array_init` and `object_init` constructors are forwarded from the library surface (#37).
- `value_kind` reads a value's kind (#37).

### Changed

- **Breaking:** `make_bool` takes `bool` instead of `u8` (#37).
- **Breaking:** `value_find` takes the key as bytes plus a length, `value_find(v, key, key_len)`, since a JSON key can hold NUL. The null-terminated form is gone (#37).
- **Breaking:** `Value`'s fields are documented as the library's layout, not its interface. Read a value through the `value_*` accessors, since the fields may change in any release (#37).
- Parsing and writing cost less: values are built once instead of zero-filled and refilled, each array and object is allocated once at its exact length, and `write_value` hands its writer large staged writes with plain bytes in runs. On the LangArena JSON benchmarks, Generate drops from 4.85s to 2.65s, ParseDom from 1.44s to 0.86s and ParseMapping from 3.59s to 2.12s (#38).
- `write_value` writes through its writer in pieces of up to 4 KiB, and a failure still reports exactly the bytes the writer took (#38).

## [0.1.3] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.2] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`.
- The std dependency moves to 10.8.3, the first std release that admits mach 8.

## [0.1.1] - 2026-12-08

### Changed

- Requires mach `^7` instead of `^7.0.0-rc.1`, and CI and CD build with mach 7.0.0.

## [0.1.0] - 2026-11-23

### Added

- Initial release for Mach 7 and `std` `^10.0.0`: JSON (RFC 8259) parser and DOM tree (`json.parse`, `json.value`), writer and streaming NDJSON emitter (`json.write`, `json.ndjson`), and structured error reporting (`json.error`).
