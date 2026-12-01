---
theme: default
title: "TC39 Proposal: Iterator Transfer"
info: |
  A proposal to add a `transfer()` method to sync and async iterators.
  Stage 0 — Seeking Stage 1
class: text-center
---

# Iterator Transfer

A TC39 Proposal

Stage 0 — Seeking Stage 1

James M Snell

---

# The Problem

Handing off an iterator does not cut off other references to it

```js
function* gen() {
  yield 'a';
  yield 'b';
}

const g = gen();
const rs = ReadableStream.from(g);
const reader = rs.getReader();

g.next();                         // Consumes 'a'
reader.read().then(console.log);  // Consumes 'b'
reader.read().then(console.log);  // done
```

The stream is locked to `reader`. The lock does not extend to the iterator underneath it.

---

# The Problem

Same with any wrapper

```js
const g = gen();
const upper = g.map((s) => s.toUpperCase());

g.next();     // { value: 'a', done: false }  -- taken from under `upper`
upper.next(); // { value: 'B', done: false }  -- 'A' is missing
```

Options available today:

1. Rely on the caller not to touch the iterator again
2. Eagerly drain the iterator into a buffer

---

# The Proposal

`transfer()` on sync and async iterators

```js
Iterator.prototype.transfer()          // returns a new iterator
%AsyncIteratorPrototype%.transfer()    // returns a new async iterator
```

```js
const g = gen();
const rs = ReadableStream.from(g.transfer());
const reader = rs.getReader();

g.next();                         // { value: undefined, done: true }
reader.read().then(console.log);  // Consumes 'a'
reader.read().then(console.log);  // Consumes 'b'
```

Modeled on `ArrayBuffer.prototype.transfer()`.

---

# Semantics

- Returns a new iterator that continues the sequence from where the original left off
- New iterator has the same prototype as the original
- The transfer does not advance the iterator or run any of its code
- Transferring an already-closed iterator returns a closed iterator

After `transfer()`, the original behaves as if finished:

|              |                                                        |
| ------------ | ------------------------------------------------------ |
| `next()`     | `{ value: undefined, done: true }`                     |
| `return()`   | `{ value: undefined, done: true }`, does **not** run cleanup |
| `throw(e)`   | Behaves as on a completed iterator                     |

Cleanup (e.g. generator `finally` blocks) belongs to the new iterator.

---

# What `transfer()` Does Not Guarantee

It invalidates references to the *original*. It does nothing about references to the *returned* iterator.

```js
const g = gen();
const t = g.transfer();

const rs = ReadableStream.from(t);
const reader = rs.getReader();

t.next();                         // Consumes 'a' -- `t` is shared
reader.read().then(console.log);  // Consumes 'b'
```

- **Giver:** pass the result straight to the consumer; don't keep it
- **Consumer:** may call `transfer()` on what it receives and use only the result

---

# Only Inactive, Unlocked Iterators Can Be Transferred

`transfer()` throws `TypeError` if the iterator is active or locked:

- A generator that is currently running
- An async iterator with pending requests
- An iterator a language construct or consuming built-in is using (`for-of`, `yield*`, `Array.from`, ...)

```js
async function* agen() {
  yield 'a';
}

const ag = agen();
const p = ag.next();     // request is pending

ag.transfer();           // TypeError

await p;
const t = ag.transfer(); // OK
```

Requests made on the original settle on the original. The new iterator starts with an empty queue.

---

# Iteration Locks

Between `next()` calls a loop's iterator is idle, so the loop needs its own protection

```js
const g = gen();

for (const x of g) {
  g.transfer();         // TypeError: cannot transfer a locked iterator
}

const t = g.transfer(); // OK: the loop has released its lock
```

Who takes the lock:

- **Language constructs:** `for-of`, `for-await-of`, `yield*`, destructuring, spread
- **Consuming built-ins:** `Array.from`, `Promise.all`, `new Map()`, `toArray`, ...

---

# Iteration Locks: Mechanism

- New internal slot `[[IterationLockCount]]`, initially 0
- Incremented on entry, decremented on any exit (after `return()` on early exit)
- A count, not a flag: nested loops can consume the same iterator
- Changed only via `AcquireIterationLock` / `ReleaseIterationLock`, also usable by host specs
- Paired Lock Records keep the count from going negative
- Only blocks `transfer()`. `next()` / `return()` / `throw()` behave as today

**Open:** lazy wrappers (`map`, `Iterator.from`, `ReadableStream.from`), user-defined iterators

---

# Iterator Helpers

Transferring a helper transfers only the helper, not the underlying iterator

```js
const g = gen();
const upper = g.map((s) => s.toUpperCase());
const t = upper.transfer();

upper.next(); // { value: undefined, done: true }
t.next();     // { value: 'A', done: false }
g.next();     // { value: 'b', done: false }  -- `g` is still reachable
```

To cut off the whole chain, transfer the source before wrapping:

```js
const upper = g.transfer().map((s) => s.toUpperCase());
```

---

# Open Question: User-Defined Iterators

Built-in iterators keep state in internal slots. User-defined iterators keep state in properties or closures.

Three approaches under consideration:

1. **Built-ins only** — throw `TypeError` for iterators without built-in internal slots
2. **Transfer protocol** — a hook (e.g. a well-known symbol method) that moves state and closes the original
3. **Generic fallback** — return a new iterator that forwards to the original; the original cannot be closed

---

# Scope

**Non-goals**

- No changes to iterator consumers beyond taking the lock (`ReadableStream.from()`, `Iterator.from()`, `Array.fromAsync()`, ...)
- Whether those APIs should transfer their inputs is a separate question for those APIs

**Related work**

- `ArrayBuffer.prototype.transfer()`
- `structuredClone` / `postMessage` transfer lists
- WHATWG Streams reader locking
- Iterator helpers / async iterator helpers

---
layout: center
class: text-center
---

# Iterator Transfer

Stage 1?

<br>

[Proposal](https://github.com/jasnell/proposal-iterator-transfer)
