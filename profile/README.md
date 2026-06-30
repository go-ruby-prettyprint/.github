<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-prettyprint/brand/main/social/go-ruby-prettyprint.png" alt="go-ruby-prettyprint" width="640"></p>

<h1 align="center">go-ruby-prettyprint</h1>
<p align="center"><strong>Ruby's <code>PrettyPrint</code> Wadler/Lindig layout engine in pure Go — MRI byte-exact, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-prettyprint.github.io">Website</a> ·
  📚 <a href="https://go-ruby-prettyprint.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-prettyprint.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-prettyprint/prettyprint/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-prettyprint is a pure-Go (no cgo) reimplementation of Ruby's **`prettyprint`** standard library — the Wadler/Lindig pretty-printing *engine* that lays out a stream of text, breakable separators and groups into a width-constrained, nicely indented document. It is a faithful, **byte-identical** port of MRI's `prettyprint.rb`: each group prints on one line when it fits within the maximum width and is otherwise broken at its breakable points, with nesting preserved — **without any Ruby runtime**. This is the *layout engine* only — the deterministic group/breakable/indent/width-fitting algorithm (the buffer, the group stack and the depth-bucketed group queue). The `pp` object inspector that *uses* it — walking an object graph and emitting `text`/`group`/`breakable` calls — is the host's job and stays in rbgo; this library is the standalone Go backend `pp` binds to. It is the layout backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), bound by `rbgo` as a native module just like go-ruby-yaml, go-ruby-regexp and go-ruby-marshal — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**prettyprint**](https://github.com/go-ruby-prettyprint/prettyprint) | the library: Ruby's `PrettyPrint` layout engine in pure Go |
| [**docs**](https://github.com/go-ruby-prettyprint/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-prettyprint.github.io/docs/) |
| [**go-ruby-prettyprint.github.io**](https://github.com/go-ruby-prettyprint/go-ruby-prettyprint.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-prettyprint/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **The engine, not the inspector.** Only the deterministic Wadler/Lindig layout
  algorithm — groups, breakables, nesting, width-fitting; the `pp` object walker
  stays host-side in rbgo.
- **MRI byte-exact.** Output matches reference Ruby's `prettyprint.rb` exactly,
  validated by a differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency runs
  the other way — `rbgo` binds it as a native module.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** Faithful port of `PrettyPrint`: **groups** that print flat
when they fit and break at their breakables when they overflow `maxwidth` (the exact
`break_outmost_groups` / depth-bucketed `GroupQueue` algorithm, so nested groups break
outermost-first), **breakables** with the `width` argument, **`nest`** and the
**`group(indent, …)`** indentation with a pluggable `genspace`, **open/close text**,
**fill mode** (`fill_breakable`), the **single-line formatter** (`singleline_format`), and
**custom `newline` / `maxwidth`**. Validated by a **differential oracle** against the
system `ruby` (`PrettyPrint.format` / `singleline_format` over a shared corpus, output
compared byte-for-byte) at 100% coverage, `gofmt` + `go vet` clean, CI green across the
six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le, s390x) and three operating
systems (Linux, macOS, Windows). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem as a
native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
