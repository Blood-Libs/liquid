# liquid (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/liquid/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/liquid/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/liquid@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/liquid/](https://blood-libs.github.io/liquid/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.203 ms | 1.155 ms | **Blood 5.69× faster** |
| WASM32 `Oz` gz | 138.0 KiB | 477.3 KiB | -71% |
| Native ELF / RSS | 591.1 KiB / 2196 KiB | 2686.8 KiB / 4104 KiB | -78% ELF |
| LLVM Tests | 33/33 passed (1.24s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood **Shopify / Jekyll Liquid** template engine (`v0.1.0`), ported independently from Rust's [`cobalt-org/liquid-rust`](https://github.com/cobalt-org/liquid-rust) for Blood `v0.0.26`.

- **100% pure Blood:** `caps: []`, **0 `unsafe`**, **0 external dependencies** (only `std`).
- **Portable:** compiles identically for native LLVM and freestanding `wasm32-unknown-unknown` (no OS clock, no disk I/O).
- **Performance-first:** pre-compiled `Template` borrowed zero-copy via `view`, read-only root `Object` borrowed without cloning across renders and `for` iterations, O(1)-memory integer ranges `(a..b)`, zero-alloc `forloop`/`tablerowloop` field reads, single pre-allocated `std.text.Builder` output stream, and a zero-allocation HTML escape fast path (`@budget(max_heap_allocs: 0)`).

---

## Installation

```sh
blood pkg add github:Blood-Libs/liquid@v0.1.0
```

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    deps: [
        Dep {
            name: "liquid"
            source: .Git { url: "https://github.com/Blood-Libs/liquid.git", tag: "v0.1.0" }
            caps: []
        }
    ]
}
```

---

## Quick Start

### 1. Pre-compiled `Template` with Read-Only `Object`

```blood
let tpl: liquid.Template = liquid.parse("Hello {{ user.name | capitalize }}! Items: {% for x in items %}{{ x }}{% unless forloop.last %}, {% endunless %}{% endfor %}")?

let ctx: liquid.Object = liquid.Object.from_json("{\"user\": {\"name\": \"ada\"}, \"items\": [\"book\", \"pen\"]}")?
let rendered: str = tpl.render(ctx)?
// => "Hello Ada! Items: book, pen"
```

### 2. One-Shot JSON Rendering

```blood
let out: str = liquid.render_json(
    "{%- liquid\n  assign total = price | times: qty | round: 2\n  echo 'Total: $' | append: total\n-%}",
    "{\"price\": 19.95, \"qty\": 3}"
)?
// => "Total: $59.85"
```

### 3. In-Memory Partials (`Engine` / `PartialStore`)

```blood
let eng: liquid.Engine = liquid.Engine.new()
eng.add_partial("card", "<article>{{ product.title | escape }}</article>")?
let ctx: liquid.Object = liquid.Object.from_json("{\"products\": [{\"title\": \"A & B\"}]}")?
let html: str = eng.render_str("{% render 'card' for products as product %}", ctx)?
// => "<article>A &amp; B</article>"
```

### 4. Custom Filters via Pure `FilterProvider` Service

```blood
priv layer ShoutFilter: liquid.FilterProvider {
    fn call_filter(call: liquid.FilterCall) -> liquid.FilterResult fails { liquid.Error } {
        if call.name == "shout" {
            let s: str = std.text.upper(call.input.to_liquid_str())
            s.push("!")
            return .Handled(.String(move s))
        }
        .NotFound
    }
}

let eng: liquid.Engine = liquid.Engine.new()
let tpl: liquid.Template = eng.parse("{{ name | shout }}")?
let ctx: liquid.Object = liquid.Object.from_json("{\"name\": \"blood\"}")?
let out: str = provide { ShoutFilter } { eng.render_with_filters(tpl, ctx)? }
// => "BLOOD!"
```

---

## API Overview

| Type / Function | Purpose |
|---|---|
| `liquid.parse(src)` / `liquid.parse_named(src, name)` | Compile a Liquid template into a reusable `Template` |
| `liquid.render(src, globals)` / `liquid.render_json(src, json)` | One-shot parse + render |
| `Template.render(tpl, globals)` / `Template.render_json(tpl, json)` | Render pre-compiled template without cloning `tpl` or `globals` |
| `Template.render_with_partials(tpl, globals, partials)` | Render with an in-memory `PartialStore` |
| `Engine` (`new`, `parse`, `add_partial`, `register_template`, `render`, `render_with_filters`, `render_str`, `render_json`, `render_named`) | Stateful pre-compiling engine with strictness & safety limits |
| `Engine.set_strict_variables`, `set_strict_filters`, `set_limits` | Configure strict variable/filter mode and recursion/step/range limits |
| `PartialStore` (`new`, `add`, `add_template`, `contains`, `get_view`, `len`) | Pure in-memory `std.SecureMap`-backed partial store |
| `Object` / `Value` / `ObjectBuilder` | Insertion-order-preserving data model + single-pass RFC 8259 JSON parser & `std.json.Value` bridge |
| `FilterProvider` / `NoCustomFilters` | Pure service/layer hook for custom filters without capturing closures |

---

## Parity & Coverage vs `cobalt-org/liquid-rust`

| Feature Area | Status | Notes |
|---|---|---|
| Delimiters & whitespace stripping (`{{-`, `-}}`, `{%-`, `-%}`) | Full | Exact Shopify Liquid & `trim_mode_test.rs` semantics |
| `{% raw %}`, nested `{% comment %}`, `{% # ... %}`, multi-line `{% liquid %}` | Full | Includes `{% raw %}` inside `{% comment %}` and `#` comments inside `{% liquid %}` |
| Literals & paths (`nil`, `empty`, `blank`, `(a..b)`, `arr[-1]`, `.first`/`.last`/`.size`/`.empty?`) | Full | Supports dynamic index expressions `a[i]` and quoted keys `a["k"]` |
| Liquid truthiness & right-to-left `and`/`or` precedence | Full | `0`/`""`/`[]`/`{}` are truthy; `a and b or c` parses as `a and (b or c)` |
| Control flow (`if`/`elsif`/`else`/`endif`, `unless`, `case`/`when`) | Full | Supports `,` and `or` separators in `when` |
| Loops (`for`, `forloop` + `parentloop`, `limit`, `offset`, `offset: continue`, `reversed`, `else`, `break`, `continue`) | Full | O(1) memory for integer ranges; zero-clone indexing for global arrays |
| `tablerow` (`cols`, `limit`, `offset`, `tablerowloop` & `tablerow`) | Full | Matches Shopify Ruby Liquid HTML row/cell output |
| `cycle` (unnamed & named), `assign`, `capture`, `increment`, `decrement`, `echo`, `ifchanged` | Full | Separate counter namespace for `increment`/`decrement` |
| Partials (`include` & isolated `render` with `with`, `for`, `as`, named args) | Full | Pure in-memory `PartialStore`; enforces `include`-in-`render` rejection & recursion limit |
| String filters (26): `append`, `prepend`, `capitalize`, `downcase`, `upcase`, `escape`/`h`, `escape_once`, `lstrip`, `rstrip`, `strip`, `strip_html`, `strip_newlines`, `newline_to_br`, `remove`/`_first`/`_last`, `replace`/`_first`/`_last`, `slice`, `split`, `truncate`, `truncatewords`, `url_encode`, `url_decode`, `size` | Full | UAX #29 grapheme clusters in `truncate`; zero-alloc clean-text `escape` fast path |
| Array filters (12): `compact`, `concat`, `first`, `last`, `join`, `map`, `reverse`, `sort`, `sort_natural`, `uniq`, `where`, `size` | Full | Nil-last ordering in `sort`/`sort_natural`; property support in `compact`/`sort`/`sort_natural`/`uniq`/`where` |
| Math filters (11): `abs`, `at_least`, `at_most`, `ceil`, `divided_by`, `floor`, `minus`, `modulo`, `plus`, `round`, `times` | Full | Checked integer overflow promotion and division-by-zero errors |
| `default` (with `allow_false: true`) & `date` (pure strftime) | Full | Supports RFC 3339, ISO 8601, human dates, and Unix epoch timestamps |
| Safety limits (`max_recursion_depth`, `max_steps`, `max_range_len`) | Full | Prevents runaway loops, huge ranges, and recursive partials |
| Filesystem partial loader & `"now"` / `"today"` OS clock in `date` | Intentionally omitted | Core is strictly `caps: []` (pure & `wasm32-unknown-unknown`); inject timestamps/partials from host |
| Arbitrary-precision decimal arithmetic (`BigDecimal`) | Not in `v0.1.0` | Uses standard `i64` / IEEE-754 `f64` (same as `liquid-rust`); use `round: N` when displaying binary-inexact decimals |

---

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

---

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `serde_json` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`2042861978253203881`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 39-liquid Benchmark Workload (Template Parse + JSON Context Decode + Full HTML Render)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.203 ms/call | 1.155 ms/call | **Blood 5.69× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2196 KiB | 4104 KiB | -46% |
| **Native ELF binary** (stripped release) | 591.1 KiB | 2686.8 KiB | -78% |
| **Release build time** (cold) | 4.4s | 20.4s | 4.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.462 ms/call | 2.157 ms/call | **Blood 4.66× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 518.8 KiB / **170.6 KiB** | 1885.8 KiB / 614.5 KiB | -72% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 351.2 KiB / **138.0 KiB** | 1280.0 KiB / 477.3 KiB | -71% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (1.24s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.69× faster natively** (`0.203 ms` vs `1.155 ms`) and **Blood is 4.66× faster in WASM32** (-71% `Oz` gz), with `0 unsafe`, `caps: []`, -78% native ELF, and -46% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).

Independent Blood port of [`cobalt-org/liquid-rust`](https://github.com/cobalt-org/liquid-rust) (commit `e9ca373802c65476809cc0a96ab1fe4b0a45e51d`, MIT / Apache-2.0).
