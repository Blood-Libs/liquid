# Changelog

All notable changes to `liquid` (Blood) are documented in this file.

## [0.1.0] - 2026-12-30

### Added

- **Pure-Blood Shopify / Jekyll Liquid template engine** (`caps: []`, `0 unsafe`, `0` external dependencies, compatible with native LLVM and freestanding `wasm32-unknown-unknown`).
- **Single-pass `[u8]` lexer & recursive-descent AST parser (`parser.blood`, `ast.blood`):**
  - Full Liquid syntax: `{{ expr | filter1: arg | filter2: k: v }}`, `{% tag ... %}`, whitespace stripping (`{{-`, `-}}`, `{%-`, `-%}`), `{% raw %}...{% endraw %}`, nested `{% comment %}...{% endcomment %}` (including `raw` inside comments), inline comments `{% # ... %}`, and multi-line `{% liquid ... %}`.
  - Literals & paths: `'...'`/`"..."` raw strings, `i64` ints, `f64` floats, booleans, `nil`/`null`, `empty`, `blank`, inclusive ranges `(a..b)`, dynamic/negative path indices `a.b[0]["c"]` / `arr[-1]`, and virtual properties `.first`, `.last`, `.size`, `.empty?`.
  - Complete standard tag set: `if`/`elsif`/`else`/`endif`, `unless`/`elsif`/`else`/`endunless`, `case`/`when` (`,` and `or` lists)/`else`/`endcase`, `for ... in ...` (`limit:`, `offset:`, `offset: continue`, `reversed`, `else`, `break`, `continue`, `forloop` + `forloop.parentloop`), `tablerow` (`cols:`, `limit:`, `offset:`, `tablerowloop`/`tablerow`), `cycle` (unnamed & named), `assign`, `capture`/`endcapture`, `increment`, `decrement`, `echo`, `ifchanged`/`endifchanged`, `include`, and isolated `render` (`with`, `for`, `as`, named args, `.liquid` fallback).
  - Exact Shopify Liquid semantics: truthiness (`0`, `0.0`, `""`, `[]`, `{}` are truthy; only `false`/`nil`/`empty`/`blank` are falsy), right-to-left `and`/`or` precedence, and comparison operators (`==`, `!=`, `<>`, `<`, `<=`, `>`, `>=`, `contains`).
- **Complete ~47 standard Shopify Liquid filters (`filters.blood`):**
  - Strings: `append`, `prepend`, `capitalize`, `downcase`, `upcase`, `escape` (`h`), `escape_once`, `lstrip`, `rstrip`, `strip`, `strip_html`, `strip_newlines`, `newline_to_br`, `remove`, `remove_first`, `remove_last`, `replace`, `replace_first`, `replace_last`, `slice`, `split`, `truncate` (UAX #29 grapheme clusters), `truncatewords`, `url_encode`, `url_decode`, `size`.
  - Arrays: `compact`, `concat`, `first`, `last`, `join`, `map`, `reverse`, `sort`, `sort_natural`, `uniq`, `where`, `size`.
  - Math: `abs`, `at_least`, `at_most`, `ceil`, `divided_by`, `floor`, `minus`, `modulo`, `plus`, `round`, `times`.
  - General & Date: `default` (with `allow_false: true`), `date` (pure RFC 3339 / ISO 8601 / human / Unix epoch parser & strftime formatter with zero OS clock dependency).
  - Extensible custom filters via `service FilterProvider` (zero closure captures).
- **Zero-copy evaluator, `PartialStore`, `Engine`, & JSON bridge (`eval.blood`, `value.blood`):**
  - Pre-compiled `Template` borrowed via `view`, immutable root `Object` borrowed read-only without cloning across renders or `for` iterations, O(1)-memory integer ranges, zero-alloc `forloop` property access, single pre-sized `std.text.Builder` output stream, and zero-alloc clean-text HTML escape fast path (`@budget(max_heap_allocs: 0)`).
  - Single-pass RFC 8259 JSON parser (`Value.from_json`, `Object.from_json`, `render_json`), `Value.from_std_json` bridge, and `Value.to_json_str`.
  - Configurable `Limits` (`max_recursion_depth`, `max_steps`, `max_range_len`), `strict_variables`, and `strict_filters`.
- **Comprehensive verification suite (33 tests including 5 `std.Tape` property tests):**
  - Ported upstream conformance suites from `cobalt-org/liquid-rust` covering tags, filters, whitespace control, partials, scope isolation, safety limits, parse errors, JSON round-trip, and fuzzing.
