<p align="center">
  <a href="https://lyren.cc/"><img src="https://raw.githubusercontent.com/lyren-lang/.github/main/profile/assets/lyren.png" width="800" alt="Lyren · The fabric of computation"></a>
</p>

<p align="center">
  <a href="https://lyren.cc/playground/"><strong>Try Lyren</strong></a> ·
  <a href="https://lyren.cc/learn/reading/">Language guide</a> ·
  <a href="https://lyren.cc/ja/learn/reading/">日本語ガイド</a> ·
  <a href="https://github.com/lyren-lang/lyren/releases">Nightly builds</a>
</p>

**Lyren is a functional language for systems programming.** You can borrow
memory, name the effects a function uses and prove properties of your code.
The compiler, formatter and language server are themselves written in Lyren.

### Two bytes, one guard

Suppose the first two bytes of a packet hold its length. What if only one
byte arrives? Here’s the parser from the [packet example](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/frames.lyr).

```lyren
let length : ref (slice u8) -> option u16 :=
  | xs when 2 ≤ slice.len xs -> some ((u16 xs[0] << 8) | u16 xs[1])
  | _                        -> none
```

The bytes `[1, 44]` give `some 300`. A single byte gives `none`.
Change the guard from `2` to `1` and the compiler
[points to the second read](https://github.com/lyren-lang/lyren#a-first-look).
The guard is what proves it safe.

### Explore the projects

| Project | Where to start |
| --- | --- |
| [**lyren**](https://github.com/lyren-lang/lyren) | [Build the compiler](https://github.com/lyren-lang/lyren#get-started), [check a proof](https://github.com/lyren-lang/lyren#dependent-types-and-proofs) or [try SIMD and GPU compute](https://github.com/lyren-lang/lyren#native-simd-and-gpu-compute). |
| [**apps**](https://github.com/lyren-lang/apps) | Build a word counter or a JSON processor and [compare the command-line tools](https://lyren-lang.github.io/apps/). |
| [**blood-benchmarks**](https://github.com/lyren-lang/blood-benchmarks) | Explore Lyren ports of the Blood benchmark suite and [inspect the measurements](https://lyren-lang.github.io/blood-benchmarks/). |

<img align="right" width="94" alt="Lyra, the guide to Lyren" src="https://raw.githubusercontent.com/lyren-lang/.github/main/profile/assets/lyra.webp">

### Get involved

Lyren is in **pre-alpha**. Check [what works today](https://github.com/lyren-lang/lyren#what-works-today)
before picking an example. If you find something unexpected, a small program
and the exact compiler revision help us reproduce it.

[Open issues](https://github.com/lyren-lang/lyren/issues) ·
[Contributor guide](https://github.com/lyren-lang/lyren/blob/main/.github/START_HERE.md) ·
[Private reporting](https://github.com/lyren-lang/lyren/security/policy)
