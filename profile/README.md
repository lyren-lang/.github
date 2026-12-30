<a href="https://lyren.cc/"><img align="right" width="280" alt="Lyren · The fabric of computation" src="https://raw.githubusercontent.com/lyren-lang/.github/main/profile/assets/lyren.png"></a>

# Lyren

**A functional language for systems programming.** Borrow a packet,
prove that a read stays in bounds, then inspect the machine code.
Lyren’s compiler, optimizer and language server are written in Lyren.

[**Try Lyren**](https://lyren.cc/playground/) · [Language guide](https://lyren.cc/learn/reading/) · [日本語ガイド](https://lyren.cc/ja/learn/reading/) · [Nightlies](https://github.com/lyren-lang/lyren/releases)

<br clear="right">

## Two bytes, one proof

A packet starts with a two-byte length. What if only one byte arrives?
Here’s the parser from [a complete Lyren program](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/frames.lyr).

```lyren
let length : ref (slice u8) -> option u16 :=
  | xs when 2 ≤ slice.len xs -> some ((u16 xs[0] << 8) | u16 xs[1])
  | _                        -> none
```

The bytes `[1, 44]` give `some 300`. A single byte gives `none`.
The function borrows the caller’s memory. The guard gives the compiler
enough information to prove both reads safe.

Try [changing the guard](https://github.com/lyren-lang/lyren#a-first-look)
from `2` to `1`. The compiler points to `xs[1]` and explains exactly
what it can no longer prove.

> **Pre-alpha.** The full dialect runs programs like this parser. A separate
> dependent checker verifies the proofs below. The compiler boots from a
> smaller language called S0. See [what works today](https://github.com/lyren-lang/lyren#what-works-today).

[Memory and tasks](#memory-and-tasks) · [Effects](#effects-you-can-see) ·
[Proofs](#proofs-about-programs) · [Native code and GPU](#from-source-to-silicon) ·
[Toolchain](#a-toolchain-that-builds-itself) · [Projects](#explore-the-projects)

## Memory and tasks

| What you control | What that looks like in Lyren |
| --- | --- |
| Who owns a value | A move transfers ownership. A loan lets another function use the value. [Use a moved value again](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/reject/owners.lyr) and the checker points out the mistake. |
| Where storage comes from | [Two boxes in one arena](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/arenas.lyr) use `with alloc scratch`. The arena gives their storage back together. |
| When to share | Ordinary ownership needs no tracing collector. [`rc` and `arc`](https://github.com/lyren-lang/lyren/blob/main/lyren/elaborate/sharing.md) make reference counting an explicit choice. |
| How long work can live | [Two scoped tasks](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/tasks.lyr) square 3 and 4. The caller awaits both and adds the results to get 25. Neither task outlives its scope. |

## Effects you can see

Who supplies the tax rate? The slash in the type of `total` tells its caller
that the function asks for a `rate`.

```lyren
let total : u32 -> u32 / rate :=
  | net -> net + div (net * rate ()) 100
```

In the [complete handler example](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/effects.lyr),
`total 200` gives `220` under `with taxed 10` and `238` under `with taxed 19`.
The handler answers the question where the policy is chosen. The calculation
stays in one place.

## Proofs about programs

Can a vector promise its length? In [numbers.lyr](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/dependent/numbers.lyr),
`doubled` joins two vectors in both orders. The type promises a result
of length `2 * (n + m)`. The implementation produces `(m + n) + (n + m)`.

```lyren
let doubled :
  ∀ {a : type 0} {m : nat} ->
    vec a m -> ∀ {n : nat} -> vec a n -> vec a (2 * (n + m)) :=
  | xs ys -> append (append xs ys) (append ys xs)
```

The dependent checker verifies the equality for every pair of lengths.
For `[7, 8]` and `[9]` the result is `[7, 8, 9, 9, 7, 8]`. Change the
declared result from `vec u32 6` to `vec u32 5` and the checker rejects it.

- [Universes](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/dependent/levels.lyr) let one definition work over numbers and over types.
- [Cubical paths](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/dependent/paths.lyr) express equality. The [circle example](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/dependent/circle.lyr) gives a type a loop of its own.
- [Tono](https://github.com/lyren-lang/lyren/tree/main/tono) is a standalone solver. It produces certificates that a separate replay package can check without importing the search algorithm.

## From source to silicon

**At compile time**, [a Gray code table](https://github.com/lyren-lang/lyren/blob/main/lyren/compiler/examples/next/tables.lyr)
uses `comptime` to evaluate a function four times. The program carries the
four results into the executable.

**At the machine level**, [Coda](https://github.com/lyren-lang/lyren/tree/main/coda)
represents programs as graphs of blocks. You can assemble, inspect, run and
optimize a graph. Coda emits native code and WebAssembly without LLVM.

| Path | What you can try |
| --- | --- |
| Native | The toolchain builds itself on Apple silicon and x86-64 Linux. [Other targets](https://github.com/lyren-lang/lyren/tree/main/coda/targets) include RISC-V Linux, x86-64 Windows and a Thumb board image, with different levels of support. |
| SIMD | [Add two vectors](https://github.com/lyren-lang/lyren/blob/main/tests/compiler/judgments/cases/lanes_alias.lyr) and check all four lanes. The example uses native vector instructions on Apple silicon and x86-64 Linux. |
| GPU | [Mark an ordinary loop for offload](https://github.com/lyren-lang/lyren/blob/main/lyren/std/shader/teams.md#offload-an-ordinary-loop). Coda emits SPIR-V for recognized kernels. An ordinary call runs on the CPU. Explicit dispatch requires a matching shader and Vulkan host. |

## A toolchain that builds itself

A small native seed translates the checked-in compiler image to machine
code. The compiler then rebuilds itself from source. The two images must
[match byte for byte](https://github.com/lyren-lang/lyren/blob/main/lyren/bootstrap/c0/core/README.md#rebuild-the-compiler).

From the root of a trusted [checkout](https://github.com/lyren-lang/lyren#get-started),
follow the [setup guide](https://github.com/lyren-lang/lyren/blob/main/.x/setup.md)
and run these commands in Bash.

```sh
./x boot
lyr=$(cat .work/boot-path)
"$lyr" run lyren/compiler/examples/next/frames.lyr
"$lyr" check --dependent lyren/compiler/examples/dependent/numbers.lyr
```

The parser reports a 300-byte frame and a short packet. The proof check
succeeds silently.

- **Build and test.** [Workspace configuration](https://github.com/lyren-lang/lyren/tree/main/lyren/build) lives in Lyren modules. Use `lyr build`, `lyr test` and `lyr task` from the same driver.
- **Edit and debug.** [The language server](https://github.com/lyren-lang/lyren/tree/main/lyren/lsp) provides hover information, references and renaming. [The debug adapter](https://github.com/lyren-lang/lyren/blob/main/lyren/cli/dap.md) lets you step through the reference evaluator and inspect local variables.
- **Work with data.** The [standard library](https://github.com/lyren-lang/lyren/tree/main/lyren/std) includes CSV and JSON, Unicode text, HTTP messages and typed queries for an in-memory SQL engine.

## Explore the projects

| Repository | Where to start |
| --- | --- |
| [**lyren**](https://github.com/lyren-lang/lyren) | Read the [working specification](https://github.com/lyren-lang/lyren/tree/main/lyren/.x/spec) alongside [executable examples](https://github.com/lyren-lang/lyren/tree/main/lyren/compiler/examples). |
| [**apps**](https://github.com/lyren-lang/apps) | Build a word counter or a JSON processor and [compare the command-line tools](https://lyren-lang.github.io/apps/). |
| [**blood-benchmarks**](https://github.com/lyren-lang/blood-benchmarks) | Explore Lyren ports of the Blood benchmark suite and [inspect the measurements](https://lyren-lang.github.io/blood-benchmarks/). |

<img align="right" width="58" alt="Lyra, the guide to Lyren" src="https://raw.githubusercontent.com/lyren-lang/.github/main/profile/assets/lyra.webp">

## Get involved

Pick a [small example](https://github.com/lyren-lang/lyren/tree/main/lyren/compiler/examples/next)
and change one line. If the result surprises you, include the program,
compiler revision and expected behavior in an [issue](https://github.com/lyren-lang/lyren/issues).

[Contributor guide](https://github.com/lyren-lang/lyren/blob/main/.github/START_HERE.md) ·
[Engineering principles](https://github.com/lyren-lang/lyren/blob/main/.github/ENGINEERING.md) ·
[Private reporting](https://github.com/lyren-lang/lyren/security/policy)
