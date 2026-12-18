# River Interfaces

This document defines the architectural boundaries for `@dashkite/river`.
For complete signatures and examples, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface contains the curried iterator and reactor combinators, stream buffering adapters, queue classes, and function-binding utilities exported to external consumers via `@dashkite/river`.
Callers and external iterables, async iterables, or callback predicates at this boundary are untrusted.
Public entry points MUST enforce argument-type preconditions via `@dashkite/generic` dispatch (or explicit queue state guards) and fail fast by throwing an `Error` on unsupported argument combinations or invalid queue operations.

- **Transformation and Async Resolution Combinators**:
  - [`map`](reference.md#map): Transforms each element of an iterable, iterator, array, or reactor using a `this`-preserving mapping function.
  - [`resolve`](reference.md#resolve): Converts an array, iterable, or reactor of promises into a reactor yielding resolved values.
  - [`spread`](reference.md#spread): Maps a function returning nested iterables or async iterables over a stream and flattens the yielded items.
  - [`tap`](reference.md#tap): Invokes a side-effect callback for each element while yielding the original stream values unchanged.
- **Branching, Filtering, and Slicing Combinators**:
  - [`tee`](reference.md#tee): Splits an iterable or reactor into a 2-tuple of independent buffered streams so both consumers observe every element.
  - [`partition`](reference.md#partition): Splits an iterable or reactor into a 2-tuple of `[ selected, rejected ]` buffered streams according to a predicate.
  - [`select`](reference.md#select) and [`reject`](reference.md#reject): Filter streams to retain elements that satisfy (`select`) or fail (`reject`) a predicate.
  - [`unique`](reference.md#unique) and [`uniquely`](reference.md#uniquely): Deduplicate stream elements directly by identity (`unique`) or by a projected selector key (`uniquely`).
  - [`drop`](reference.md#drop) and [`take`](reference.md#take): Discard (`drop`) or retain (`take`) a leading element count (`Number`) or a leading run matching a predicate (`Function`).
- **Multi-Stream Composition Combinators**:
  - [`merge`](reference.md#merge): Interleaves elements from two iterables or two reactors in alternating steps until both sources complete.
  - [`zip`](reference.md#zip): Pairs corresponding elements from two iterables or two reactors into 2-element tuples until either source completes.
- **Terminal Reductions, Predicates, and Drivers**:
  - [`all`](reference.md#all) and [`any`](reference.md#any): Evaluate short-circuiting universal (`all`) and existential (`any`) predicates across iterables, iterators, arrays, or reactors.
  - [`collect`](reference.md#collect): Materializes an iterable, array, or reactor into an `Array` (or a Promise resolving to an `Array`).
  - [`each`](reference.md#each) and [`start`](reference.md#start): Exhaust a stream for side effects with an element callback (`each`) or drive a lazy stream directly to completion (`start`).
  - [`find`](reference.md#find): Returns the first element satisfying a predicate, or `undefined` when no element matches.
  - [`group`](reference.md#group): Partitions elements into a `Map` keyed by a selector function.
  - [`reduce`](reference.md#reduce): Folds a stream from an initial seed value through an accumulator function.
- **Buffered Adapters, Queues, and Invocation Helpers**:
  - `BufferedIterator` and `BufferedReactor`: Pull-driven buffered wrappers (`make`, `push`, `next`) over synchronous iterators and asynchronous reactors.
  - `IteratorQueue` and `ReactorQueue`: Imperative producer-consumer stream queues (`make`, `enqueue`, `dequeue`, `close`, `next`) that enforce open-queue and non-empty dequeue invariants.
  - `apply` and `bind`: Curried, polymorphic `@dashkite/generic` helpers for invoking (`apply`) or binding (`bind`) functions with an explicit `this` receiver in either receiver-first or function-first argument order.

## Internal Interfaces

Internal interfaces represent cross-module reuse boundaries among sibling combinators and adapter classes inside `src/`.
Callers at these boundaries are trusted.
Internal cross-module calls rely on upstream generic dispatch contracts and MUST NOT duplicate defensive guards.

- **Buffered Fan-Out Adapters (`src/buffered/iterator.coffee`, `src/buffered/reactor.coffee`, `src/buffered/index.coffee`)**:
  - `BufferedIterator` and `BufferedReactor`: Consumed internally by `src/tee.coffee` and `src/partition.coffee` to buffer values pushed from a shared upstream generator across paired consumer streams, and re-exported through `src/buffered/index.coffee`.
- **Composed Filtering Primitives (`src/select.coffee`, `src/uniquely.coffee`)**:
  - `select` (`src/select.coffee`): Consumed internally by `src/reject.coffee` with a negated predicate while preserving `this` binding.
  - `uniquely` (`src/uniquely.coffee`): Consumed internally by `src/unique.coffee` with the `identity` selector function.
- **Queue Module Aggregator (`src/queue/iterator.coffee`, `src/queue/reactor.coffee`, `src/queue/index.coffee`)**:
  - `IteratorQueue` and `ReactorQueue`: Aggregated by `src/queue/index.coffee` for root package re-export in `src/index.coffee`.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries between internal and public categories provided they update the Contract Triad in lockstep:
1. Update Code: Add `@dashkite/generic` or explicit boundary precondition checks when promoting an internal symbol to public, or remove redundant defensive guards when demoting a public symbol to internal.
2. Update Tests: Add or update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
