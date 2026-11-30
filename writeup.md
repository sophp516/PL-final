# A Bytecode-Level Tracer for the Emacs Lisp VM

Sophie Park (f006vnb)

A note on scope: I didn't have time to attempt the stretch goals, so this
project covers only the main deliverable: the bytecode-level tracer itself
(per-function instruction and cons counts, plus the evaluation below).

## 1. Survey: how Emacs code gets profiled today, and what's missing

This project aims to figure out exactly how many bytecode instructions did function F execute, and how many cons cells did it allocate. I will go through each tool,
what it actually measures, and why it falls short of that question.

### profiler.el (the sampling profiler)

`M-x profiler-start` is the modern, built-in profiler. It works by
sampling: a timer fires roughly every millisecond
(`profiler-sampling-interval`, in CPU time), and on each tick the
profiler records the current Lisp backtrace. The report is a call tree
weighted by how many samples landed in each function. It also has a
memory mode that records backtraces at allocation points.

Sampling is a good design for finding hotspots in big programs with low
overhead, but it is statistical by construction. A function that runs
for 50 microseconds per call will be invisible unless it is called
enough times that samples happen to land in it, and two runs of the
same program produce different numbers. The memory profiler reports
bytes observed at sampled allocation events, not a complete
per-function count. Since the point of this project is to compare two
implementations of the same small function, sample counts are too noisy
to be useful here ("0 samples vs 1 sample" doesn't say much).

### elp.el (the instrumenting profiler)

`elp-instrument-function` wraps a function so every call records
wall-clock time and bumps a call counter. Unlike the sampler it is
exact about call counts, but the per-call measurement is still time,
which is noisy (GC pauses, other processes, CPU frequency scaling) and
gets distorted by the instrumentation itself. The wrapper's overhead is
significant relative to a small function's body, and small functions
are exactly what my experiments measure. It also measures nothing about
allocation.

### benchmark-run and benchmark.el

`(benchmark-run N FORM)` evaluates a form N times and reports elapsed
time, GC runs, and GC time. This is the standard tool for A/B timing
comparisons at the REPL, and it is what you would normally reach for to
compare two evaluators. But it only measures the whole expression, with
no per-function breakdown, and it is still time, so runs have to be
repeated and averaged, and small differences drown in noise.

### memory-use-counts and cons-cells-consed

The C core keeps global counters of every object ever allocated, by
type; `memory-use-counts` returns them and `cons-cells-consed` is the
cons one. These are exact and deterministic, which is the right kind of
number, but they are global. You can bracket a form with two reads and
subtract to get "this form consed K cells," which is basically
benchmark-style whole-expression granularity again. There is no way to
attribute the K cells to the functions that allocated them. This
project is more or less the per-function version of these counters.

### trace.el

`trace-function` logs every call and return of a function with its
arguments and nesting depth. Useful for understanding control flow, but
it counts nothing. Turning the log into counts would mean
post-processing, and it still gives no instruction or allocation
information.

### disassemble

`M-x disassemble` prints a function's compiled bytecode. This is the
static side of the picture: you can see what instructions could execute
and hand-simulate small cases. What it can't tell you is what did
execute: how many iterations a loop ran, which branches were taken, how
counts scale with input. It is still very useful for validation,
though. For a straight-line function the hand count from the
disassembly must equal the traced count exactly, and I use that as the
correctness gate for the whole project.

### byte-code-meter

Buried in `bytecode.c` is `BYTE_CODE_METER`, a compile-time option (off
by default, and off in every distributed build) that makes the VM count
executed opcodes into a global histogram keyed by opcode pairs. In
spirit this is the closest existing thing to this project, since it
counts exact instructions from inside the dispatch loop, but it
aggregates globally per opcode, with no per-function attribution and
nothing about allocation. It also forces the VM into its slower
switch-based dispatch mode. It was still encouraging to find, since it
means the instrumentation point this project uses is one Emacs
developers have reached for before.

### Summary

| Tool | Exact? | Per-function? | Instructions? | Allocation? |
| --- | --- | --- | --- | --- |
| profiler.el | no (sampled) | yes | no | bytes, sampled |
| elp.el | calls yes, time no | yes | no | no |
| benchmark-run | no (time) | no | no | GC runs only |
| memory-use-counts | yes | no | no | yes, global |
| trace.el | n/a | yes | no | no |
| disassemble | static only | yes | static listing | no |

No existing tool is exact, per-function, and aware of both instructions
and allocation at once. That combination is what this project adds, and
it is what makes clean comparisons of evaluation strategies possible:
the numbers are deterministic, so a single run is enough, and ratios
between two implementations actually mean something.

## 2. Design

The tracer is about 120 lines of C across two files of Emacs 30.1
(`patches/bytecode-tracing.patch`), plus a small Elisp front end.

### Attribution

The original plan assumed I would have to maintain my own "currently
executing function" variable, restored with `record_unwind_protect`
across nested calls and non-local exits. Reading `exec_byte_code`
showed that Emacs 30 already does all of this. The VM keeps its own
frame stack in a per-thread buffer (`struct bc_frame`), and
`current_thread->bc.fp->fun` is the running byte-code object. Frames
are pushed on function entry and popped on `return`, and the
`catch`/`throw` machinery saves and restores the frame pointer, so
attribution survives non-local exits without any code of mine. A
function calling another byte-compiled function doesn't even recurse in
C; the `call` opcodes have a fast path that jumps straight back to the
frame-setup code.

### Counting bytecodes

The interpreter is compiled threaded on this platform: each instruction
ends with a computed goto (`NEXT`) straight to the next instruction's
code, so there is no per-instruction loop top to hook. Every executed
instruction is dispatched by exactly one `NEXT` (or its loop-entry twin
`FIRST`), so a guarded increment inside `NEXT` counts instructions
exactly. The non-threaded build gets the same increment at the top of
its switch loop.

### Counting conses

`Fcons` gets the same guarded increment. In 30.1 the C list builders
(`list1`..`list5`, `listn`, `make-list`) all funnel through `Fcons`, so
this catches essentially all list allocation reachable from Lisp.
Allocation by interpreted (non-compiled) Lisp is attributed to the
nearest enclosing byte-code frame.

### Data model

A `staticpro`'d eq hash table maps the byte-code object to a cons of
two fixnums `(ops . conses)`. Keying by the object avoids the
anonymous-closure naming problem at trace time; names are resolved at
report time by one sweep over the obarray. A one-entry cache makes the
common case (many increments for the same function in a row) a single
pointer compare, and a reentrancy flag keeps the tracer from counting
its own allocation.

### Validation

The gate test uses the fact that a straight-line function executes each
instruction in its `disassemble` listing exactly once, so the traced
count must equal the listing length. It does: 4 for `(+ x 3)` (`dup`,
`constant`, `plus`, `return`). One early false alarm was instructive. A
two-call test read 4 ops instead of the expected 8, and it turned out
the byte compiler had turned `(+ x 1)` into a single `add1` opcode, so
the tracer was right and my hand count was wrong. Exact cons counts
(100 `push`es = 100 conses), nested-call attribution, and attribution
after `throw` are all locked in by the ERT suite.

## 3. Evaluation

All measurements are on the midterm lambda-calculus interpreter
(substitution-based, normal-order), byte-compiled, in a build without
native compilation. I use two terms, both normalizing to the Church
numeral 24: *arith* = 2^3 * 3 (no recursion combinator) and *fact4* =
factorial 4 (Y combinator). Counts are totals over one traced run. A
determinism check first confirms that two runs of the same cell give
identical counts, so there are no error bars; each cell is just the
answer.

| experiment | bytecodes | conses |
| --- | ---: | ---: |
| arith, recursive | 28,314 | 691 |
| arith, tail-recursive | 40,454 | 1,759 |
| fact4, recursive | 13,857,874 | 403,619 |
| fact4, tail-recursive | 14,687,034 | 477,311 |
| arith, lexical | 28,314 | 691 |
| arith, dynamic | 28,761 | 691 |
| fact4, lexical | 13,857,874 | 403,618 |
| fact4, dynamic | 13,900,685 | 403,618 |

### Recursive vs tail-recursive: hypothesis refuted

The plan hypothesized that the tail-recursive evaluator would execute
fewer bytecodes and allocate less, "since it builds no deferred stack
of pending work." The exact counts say the opposite: +43% bytecodes and
+155% conses on *arith*, +6% / +18% on *fact4*. The explanation is that
the recursive version's deferred work lives on the C stack, which
neither counter sees, while the explicit-stack version heap-allocates a
cons-list frame for every application node and spends extra
instructions on driver-loop dispatch. What the tail-recursive version
buys is something these counters don't measure (it can't blow the C
stack), and it pays for it in everything they do measure. Wall-clock
timing noise would likely have hidden this tradeoff.

### Lexical vs dynamic: real but much smaller than expected

Dynamic binding costs +1.6% bytecodes on *arith* and +0.3% on *fact4*,
with identical cons counts. The specbind/unbind machinery I expected to
see is real, but it runs inside C (`funcall` binds dynamic arguments
via the specpdl), not as extra bytecodes, and a `varref` is one
instruction just like a `stack-ref`. So the famous cost of dynamic
binding is mostly invisible at the bytecode-count level. Measuring it
directly would need the specpdl stretch goal.

## 4. Limitations and future work

- **Conses only.** Vectors, strings, records and floats aren't counted;
  neither is C-internal cons allocation that bypasses `Fcons` (rare in
  30.1). Counts are a documented undercount of total allocation.
- **The C stack is invisible.** As the recursion experiment showed, work
  moved from heap to C stack disappears from both counters. Peak specpdl
  / frame-stack depth per function (stretch goal 2) would restore that
  visibility.
- **Native compilation bypasses the VM.** `.eln` code never enters
  `exec_byte_code`; the demo build disables native-comp so counts can't
  silently read zero.
- **Interpreted code.** Interpreted functions execute no bytecode, so
  their ops aren't counted, and their allocation is attributed to the
  nearest byte-compiled caller. Everything measured has to be
  byte-compiled, which the harness does explicitly.
- **Stretch goals not attempted yet:** call-graph edges from the `call`
  opcodes, closure/specpdl tracking, flame-graph export.
