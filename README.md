# liquid (Blood)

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

## License & Attribution

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).

Independent Blood port of [`cobalt-org/liquid-rust`](https://github.com/cobalt-org/liquid-rust) (commit `e9ca373802c65476809cc0a96ab1fe4b0a45e51d`, MIT / Apache-2.0).
