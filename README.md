# Iterator Transfer

A proposal to add a `transfer()` method to sync and async iterators. It
returns a new iterator that takes over the original's state and leaves the
original closed.

`transfer()` cuts off existing references to the original iterator. It does
not stop the returned iterator from being shared (see
[What `transfer()` does not guarantee](#what-transfer-does-not-guarantee)).

## Status

**Stage:** 0

**Champion(s):** James M Snell (@jasnell)

**Author(s):** James M Snell (@jasnell)

This proposal has not yet been presented to TC39.

## Motivation

Many APIs that consume an iterator expect to be its only consumer:
`ReadableStream.from()`, iterator helpers such as `.map()`, and library code
that buffers or pipes values. But the language gives code that hands off an
iterator no way to cut off other references to it. Anyone still holding the
original can call `next()`, `return()`, or `throw()` and take values from
the "exclusive" consumer.

```js
function* gen() {
  yield 'a';
  yield 'b';
}

const g = gen();
const reader = ReadableStream.from(g).getReader();

g.next();                         // Consumes 'a'
reader.read().then(console.log);  // Consumes 'b'
```

The stream is locked to `reader`, but the lock doesn't extend to the iterator
underneath it. The same happens with any wrapper:

```js
const g = gen();
const upper = g.map((s) => s.toUpperCase());

g.next();     // { value: 'a', done: false }  -- taken from under `upper`
upper.next(); // { value: 'B', done: false }  -- 'A' is missing
```

Today a consumer can only trust the caller not to touch the iterator again,
or drain it eagerly into a buffer, which defeats laziness, fails on infinite
sequences, and loses backpressure.

### The proposed solution

`transfer()` moves the iterator's internal state into a new iterator object
and closes the original:

```js
const g = gen();
const reader = ReadableStream.from(g.transfer()).getReader();

g.next();                         // { value: undefined, done: true }
reader.read().then(console.log);  // Consumes 'a'
reader.read().then(console.log);  // Consumes 'b'
```

This is modeled on `ArrayBuffer.prototype.transfer()`, which moves ownership
of a buffer's contents and detaches the original. Both share the same limit:
whoever holds the new object can share it.

## API

```js
Iterator.prototype.transfer()          // returns a new iterator
%AsyncIteratorPrototype%.transfer()    // returns a new async iterator
```

### Semantics

- Returns a new iterator, with the same prototype as the original, that
  continues the sequence from where the original left off. A transferred
  generator is still a generator object.
- The transfer does not advance the iterator or run any of its code.
- Transferring an already-closed iterator returns a closed iterator.
- After `transfer()`, the original acts as if it has finished:
  - `next()` and `return()` return `{ value: undefined, done: true }`.
    `return()` does **not** run cleanup, such as generator `finally` blocks.
    Cleanup belongs to the new iterator.
  - `throw(e)` behaves as it would on a completed iterator.

### What `transfer()` does not guarantee

`transfer()` invalidates references to the *original* iterator, not to the
*returned* one. Any code that holds the returned iterator can use it:

```js
const g = gen();
const t = g.transfer();
const reader = ReadableStream.from(t).getReader();

t.next();                         // Consumes 'a' -- `t` is shared
reader.read().then(console.log);  // Consumes 'b'
```

So the giver should pass the result of `transfer()` straight to the consumer.
A consumer that doesn't trust its caller can call `transfer()` on the
iterator it receives and use only the result.

### Active and locked iterators

`transfer()` throws a `TypeError` if the iterator is **active**:

- a generator that is currently running, such as `g.transfer()` called from
  inside `g`'s body, or
- an async iterator with pending requests.

```js
const ag = agen();
const p = ag.next();     // request is pending
ag.transfer();           // TypeError

await p;
const t = ag.transfer(); // OK
```

Every request made on the original settles on the original, and the new
iterator starts with an empty queue.

It also throws if the iterator is **locked**. Between `next()` calls, an
iterator being consumed by a loop is idle, so without a lock the loop body
could transfer it and the loop would quietly end early:

```js
for (const x of g) {
  g.transfer();          // TypeError: `g` is locked by the loop
}

const t = g.transfer();  // OK: the loop has released its lock
```

These consumers take the lock while they use an iterator:

- **Language constructs:** `for-of`, `for-await-of`, `yield*`, array
  destructuring (binding and assignment), and spread.
- **Built-ins that finish consuming within the call:** `Array.from`,
  `Array.fromAsync`, `TypedArray.from`, the `Map` / `Set` / `WeakMap` /
  `WeakSet` constructors, `Object.fromEntries`, the `Promise` combinators,
  and the consuming iterator methods (`toArray`, `reduce`, `forEach`, `some`,
  `every`, `find`).

The lock only blocks `transfer()`. Calling `next()`, `return()`, or
`throw()` during a loop works as it does today.

#### How the lock works

Iterators get a new internal slot, `[[IterationLockCount]]`, initially 0. A
consumer increments it after getting the iterator and decrements it when it
finishes for any reason. On an early exit, the decrement happens after
`return()`, so cleanup still runs.

It is a count, not a flag, because nested consumers can hold the same
iterator:

```js
for (const x of g) {
  for (const y of g) break;  // Count goes 2, then back to 1
  g.transfer();              // Still TypeError
}
```

The lock belongs to the running construct, not the object that started it.
A generator suspended inside `yield*` can still be transferred, and its lock
on the inner iterator moves with it:

```js
function* outer() {
  yield* src;
  yield 'after';
}

const o = outer();
o.next();                // `o` is now inside `yield*`
src.transfer();          // TypeError: `src` is locked
const t = o.transfer();  // OK: `o` itself is not locked

t.next();                // `yield*` continues in `t`; `src` still locked
t.next();                // `yield*` finished: { value: 'after', ... }
src.transfer();          // OK
```

Destructuring can also run user code, and even suspend, between `next()`
calls:

```js
function* g(it) {
  const [a = yield, b] = it;  // suspends mid-pattern
}
```

Without the lock, transferring `it` at that point would leave `b` bound to
`undefined`.

The lock can be observed only through `transfer()`, so engines can skip it
when user code can't reach the iterator, as in `const [a, b] = arr`.

#### Lock invariants

- The count changes only through `AcquireIterationLock(iterator)`, which
  returns a Lock Record, and `ReleaseIterationLock(lockRecord)`, which asserts
  the record hasn't been released yet. Host specs such as WHATWG Streams can
  use these operations, but user code can't.
- Each release needs a matching Lock Record and happens at most once, so the
  count can't go negative.
- Consumers acquire after `GetIterator` succeeds and release at a single
  point that covers every completion. Host specs must also release on
  cancellation and errors.
- Over a sync iterable, `for await` and `yield*` lock the sync iterator, not
  the async-from-sync wrapper.
- The count can leak upward. A construct that is suspended and never resumed,
  such as an abandoned generator inside `yield*`, keeps its iterator locked
  for good. Engines that use a fixed-width count should saturate rather than
  wrap.

#### Open questions

- **Lazy wrappers.** Iterator helpers, `Iterator.from`, `Iterator.concat`,
  and `ReadableStream.from()` hold their iterator for as long as the wrapper
  exists. Locking would make `g.transfer()` throw after `g.map(...)`, closing
  the gap described in [Iterator helpers](#iterator-helpers). But a wrapper
  dropped without `return()` would leave its source locked forever.
- **User-defined iterators.** An ordinary object can't gain an internal slot
  after it is created, so the count may need to live in a side table kept by
  the engine.

### Iterator helpers

Transferring a helper moves only the helper's state, including its reference
to the underlying iterator. The underlying iterator is not transferred:

```js
const upper = g.map((s) => s.toUpperCase());
const t = upper.transfer();

upper.next(); // { value: undefined, done: true }
t.next();     // { value: 'A', done: false }
g.next();     // { value: 'b', done: false }  -- `g` is still reachable
```

To cut off the whole chain, transfer the source before wrapping it:
`g.transfer().map(...)`.

### Transferring user-defined iterators

Built-in iterators keep their state in internal slots, so the engine can move
it. User-defined iterators keep state in properties or closures that the
engine can't see. There are three possible approaches:

1. **Built-ins only.** `transfer()` throws a `TypeError` on other iterators.
   This is simple and can't fail silently, but user-defined iterators can't
   use it.
2. **A transfer protocol.** User-defined iterators implement a hook, such as
   a well-known symbol method, that moves their state and closes the
   original.
3. **A generic fallback.** `transfer()` returns a new iterator that forwards
   to the original. This works for any iterator, but the original can't be
   closed, so exclusivity relies on nobody calling it directly.

## Non-goals

Apart from taking the iteration lock, this proposal does not change APIs that
consume iterators. Whether APIs such as `ReadableStream.from()` should
transfer the iterators they receive is a question for those APIs.

## Prior art and related work

- [`ArrayBuffer.prototype.transfer()`](https://github.com/tc39/proposal-arraybuffer-transfer)
- `structuredClone(value, { transfer })` and `postMessage` transfer lists
- [WHATWG Streams](https://streams.spec.whatwg.org/) reader locking, which
  doesn't extend to the stream's source
- Move semantics in Rust and C++. Like C++, JavaScript has no compile-time
  checks, so `transfer()` closes the original at runtime and relies on
  convention for the new object.
- [Iterator helpers](https://github.com/tc39/proposal-iterator-helpers) and
  [async iterator helpers](https://github.com/tc39/proposal-async-iterator-helpers)

## Specification

The specification text has not been written yet. Once it exists, it will be
in [`spec.emu`](./spec.emu).
